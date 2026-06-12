# Research: sources/cmake/Source/CursesDialog/form/frm_win.c

## Purpose
`frm_win.c` manages the outer window assigned to a form. This is the parent window from which subwindows may be derived and, if no explicit window is set, it falls back to `stdscr`.

## Important APIs/Data Structures
- Exported APIs: `set_form_win`, `form_win`.
- Uses `FORM::win`.

## Control Flow
- `set_form_win` rejects changes while the form is posted, otherwise stores the caller-supplied window.
- `form_win` normalizes the form and returns `f->win` if set, else `stdscr`.

## Dependencies
- Includes `form.priv.h`.
- Uses `Normalize_Form`, `_POSTED`, and the global curses window `stdscr`.

## Integration Points
- `Get_Form_Window(form)` in private code resolves the actual drawing window from this outer window plus any subwindow.
- `post_form` and `frm_driver.c` ultimately depend on this configuration when deriving or copying field windows.

## Risks
- The fallback to `stdscr` is convenient but implicit; callers that forget to set a window still get a live target.
- Like `frm_sub.c`, geometry mismatches are only discovered later during posting.

## Test/Build Signals
- Very small surface area.
- Regression checks should confirm posted-state rejection and correct fallback behavior when no window has been assigned.
