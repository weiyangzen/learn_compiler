# Research: sources/cmake/Source/CursesDialog/form/frm_cursor.c

## Purpose
Implements the public API for restoring the curses cursor to the form driver’s expected position.

## Important APIs/Data Structures
The file exports `pos_form_cursor(FORM*)`. It validates the form, ensures it is posted, and delegates actual positioning to `_nc_Position_Form_Cursor(form)`.

## Control Flow
The function returns `E_BAD_ARGUMENT` for null forms, `E_NOT_POSTED` for unposted forms, and otherwise calls the internal positioning helper and returns its result.

## Dependencies
Depends on `form.priv.h` for status flags, ETI return macros, and the `_nc_Position_Form_Cursor(...)` declaration. It requires the form posting machinery elsewhere in the bundled library.

## Integration Points
Both `cmCursesMainForm::PrintKeys()` and `cmCursesLongMessageForm::UpdateStatusBar()/PrintKeys()` call `pos_form_cursor(...)` after writing toolbar/status text so input resumes at the active field position.

## Risks
Cursor correctness is delegated entirely to an internal helper not present in this subset, so failures can be non-local. Calling this on unposted or partially initialized forms produces explicit errors that callers need to respect.

## Test/Build Signals
Runtime validation should ensure that after status-bar redraws the cursor returns to the current editable field. The curses UI exercises this path frequently during normal operation.
