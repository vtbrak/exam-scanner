# Exam Scanner web app — build plan and progress

Started 2026-09-25. The spec is `../App Description.md`. The camera prototype is `../camera-test/index.html`, tested on the user's iPhone.

## Files (upload all of these except this plan to GitHub Pages)

| File | Contents |
|---|---|
| `index.html` | App shell and CSS (light and dark mode) |
| `engine.js` | Sheet detection, flattening and bubble reading; `Scanner` (live camera); `scanPhoto()` |
| `logic.js` | Mapping and roster import checks, keys, grading, review flags, item analysis, grade and change-log CSVs |
| `pdfgen.js` | PDF writer: scanned-sheet archive, printed answer keys (scannable in key-check mode) |
| `app.js` | IndexedDB storage, screens, actions, backup and restore |
| `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Offline use and Add to Home Screen |

## Status (2026-09-25): version 1.0.0 built and tested on a computer

Tested in the browser pane with fixtures in `../test-images/app/` (CSV versions of the example mapping and roster, plus 9 synthetic sheets):
- **Imports:** mapping import with all checks; roster import and update (preview of added, removed and renamed students; papers re-matched and logged).
- **Scanning:** all 9 fixture sheets, plus the 7 earlier synthetic photos and the real sheet `IMG_3698`, read correctly. Flags work for blank, double mark, not on roster, no form and duplicate.
- **Live camera loop:** tested with a fake camera stream. It captures once per sheet, and the toast shows name, form, score and a review warning.
- **Review:** resolve actions (set form, use this paper, confirm blank, keep double mark, acknowledge missing papers); tap-to-fix on the image, logged.
- **Exports:**
  - The grade CSV header matches `output headers.csv` exactly, with CRLF line endings.
  - The item analysis and change log CSVs follow the approved columns.
  - The scanned-sheets PDF has one page per paper, with papers not on the roster last.
- **Printed answer keys:** the PDF prints and scans back in key-check mode, reporting differences correctly.
- **Keys:** key edit and drop, with regrade preview, carry to all forms and are logged.
- **Backup and restore:** round trip gives identical grades, and the images come back.

Not yet tested on the iPhone:
- the real camera in Home Screen mode
- sharing several files at once
- storage persistence

## Possible follow-ups
- The bubbles are small targets for tap-to-fix on a phone (about 20 pt apart). Consider pinch-zoom on the paper image if mis-taps happen.
- Manual taps can create multi-letter answers without a flag; the change is logged and the score updates.

## Publishing (since 2026-11-04: pushed by git, no manual uploads)
- `app/` is a git clone of **github.com/vtbrak/exam-scanner** (branch `main`); GitHub Pages serves it at https://vtbrak.github.io/exam-scanner/.
- Login: a fine-grained token for that repo only, saved in the macOS Keychain as its own entry: tied to the repo path (`credential.useHttpPath true` in `app/`) and under the account name `exam-scanner-token` (the remote URL is `https://exam-scanner-token@github.com/vtbrak/exam-scanner.git`), so other repos' `vtbrak` logins never replace or clear it. To replace it, run `zsh .claude/github-login.sh` in the user's Terminal; it erases nothing and tests the login.
- Release: bump the version (below), test, then `git commit` and `git push` from `app/`. Check the Pages run at https://api.github.com/repos/vtbrak/exam-scanner/actions/runs; a GitHub 500 on "Deploy to GitHub Pages" is transient (push an empty commit to retry). Then confirm with https://vtbrak.github.io/exam-scanner/app.js.

## Releasing an update (avoids the phone loading stale files)
- Bump the version in **three** places: `APP_VERSION` in `app.js`, the `?v=` on the four script tags in `index.html`, and `CACHE` in `sw.js` (when its file list or logic changes).
- `sw.js` fetches with `cache: "no-cache"`, so the phone checks GitHub for changes instead of reusing a copy for up to 10 minutes (added in 1.1.0).
- The version shows at the bottom of the app's home screen, so the user can check which version is loaded.

## Decisions made while building

- **Answers per paper:** strings, where `""` = blank, `"C"`, or `"AD"`. Manual fixes override the scan. The darkness threshold only affects new scans; it never re-reads fixed papers.
- **Keys:** the master (Form A) key and the dropped set are the source of truth. B and C keys are derived through the letter mapping, so an edit on any form carries to the others.
- **Grading:** correct if the answer is one letter contained in the key, or equals a two-letter key. A dropped question gives 2 points, `Drop`. Grade CSV columns are exactly `../output headers.csv`, numbered by the student's own form.
- **Export blocking:** grade CSV and item analysis are blocked until scanning flags are resolved. Missing papers don't block; the export asks you to acknowledge them first (`ackMissing`, logged). Papers from students not on the roster are left out and don't block. The image PDF and change log can be exported any time.
- **Flag resolutions:** confirm blank (→ `BNK`), confirm faint, keep a double mark (scored wrong), assign a student from the roster, choose the form, "form is correct" (wrong-form flag), "use this paper" (duplicates; the others are excluded), acknowledge a missing paper.
- **Possible wrong form:** flagged when another form's key scores at least 3 more questions correct (`WRONG_FORM_MARGIN` in logic.js; was 6).
- **No form:** Form A/B/C buttons show each key's score and mark the likely form. Answer flags are computed without a form; a double mark on a two-answer key clears once the form is set.
- **Image PDF:** one page per paper, sorted by last name, with a header line: name, ID, form, score.
- **Testing without a camera:** the test hook `window.ES.scanImage(url)` adds a photo as a capture. Test fixtures: CSV versions of the example mapping and roster, plus synthetic sheets filled from those keys and IDs.

## Next steps (roadmap, 2026-10-07)

**Done (2026-10-13):** 1.1.0 is on GitHub and loading on the iPhone. The user ran a trial with the real mapping and roster files: up and running.

**Before the first exam (remaining)**
- Feed the exported Grades CSV into the exam grade tool (user is doing this) and confirm it accepts `BNK`, `AB`, `Drop` and `80.0`.

**Before the first exam (original list)**
1. Upload the changed `app.js`, `logic.js` and `pdfgen.js` to GitHub.
2. Trial run on the iPhone with a few filled-in sheets, including Form C: scan → review → export → back up. Close the app and reopen it to confirm the data is still there.
3. Import the real Exam Maker mapping CSV and the real roster CSV. Optionally drop them in the project folder for a pre-check.
4. Feed the trial Grades CSV into the exam grade tool to confirm it accepts `BNK`, `AB`, `Drop` and `80.0`.

**After the first exam**
- Tune the darkness threshold (27%) from real exam data; 22% would reduce "faint" flags.
- Watch the wrong-form margin (3) for false flags on low scorers.
- Add pinch-zoom on the paper image if tap-to-fix mis-taps happen.

**Later / optional**
- Answer keys two per page.
- Other sheet layouts (more questions, a different ID length).
- Better handling of curled or folded sheets (low priority).
