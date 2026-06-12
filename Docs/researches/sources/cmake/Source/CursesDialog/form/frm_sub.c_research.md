# Research: sources/cmake/Source/CursesDialog/form/frm_sub.c

## Purpose
`frm_sub.c` manages the subwindow associated with a form. This is the application-facing place to install the drawing target beneath the outer form window.

## Important APIs/Data Structures
- Exported APIs: `set_form_sub`, `form_sub`.
- Uses `FORM::sub` and posted-state bits.

## Control Flow
- `set_form_sub` rejects changes while the form is posted, otherwise normalizes the form and stores the `WINDOW *`.
- `form_sub` normalizes the form and returns `Get_Form_Window(f)`, which means it returns the effective drawing window rather than the raw stored pointer.

## Dependencies
- Includes `form.priv.h`.
- Uses `Normalize_Form`, `Get_Form_Window`, and `_POSTED`.

## Integration Points
- `post_form` and `frm_driver.c` render through `Get_Form_Window(form)`, so this setting directly controls where visible fields are painted.
- `frm_win.c` provides the outer form window; this file provides the inner drawing target.

## Risks
- The getter intentionally exposes the effective subwindow, not just `form->sub`; callers expecting the raw stored pointer may see fallback behavior instead.
- There is no validation that the supplied window geometry can hold the form until `post_form` runs.

## Test/Build Signals
- Low build complexity.
- Runtime checks should cover posted-state rejection and the interaction between default/fallback windows and an explicitly assigned subwindow.
