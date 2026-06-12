# Research: sources/cmake/Source/CursesDialog/form/frm_page.c

## Purpose
`frm_page.c` provides the public API for selecting and querying the current page of a form. It is the public wrapper around the lower-level page transition machinery in `frm_driver.c`.

## Important APIs/Data Structures
- Exported APIs: `set_form_page`, `form_page`.
- Works on `FORM::curpage`, `FORM::maxpage`, `FORM::current`, and `FORM::status`.

## Control Flow
- `set_form_page` validates the form pointer and page number first.
- If the form is not posted, it updates `curpage` directly and resets `current` to `_nc_First_Active_Field(form)`.
- If the form is posted, it rejects calls from inside driver hooks (`_IN_DRIVER`), validates the current field with `_nc_Internal_Validation`, runs field/form termination hooks, delegates to `_nc_Set_Form_Page`, then runs init hooks and refreshes the new current field.
- `form_page` just returns `Normalize_Form(form)->curpage`.

## Dependencies
- Includes `form.priv.h`.
- Depends on `_nc_First_Active_Field`, `_nc_Internal_Validation`, `_nc_Set_Form_Page`, `_nc_Refresh_Current_Field`, and hook macros.

## Integration Points
- The actual page rendering and current-field installation live in `frm_driver.c`.
- `post_form` also uses `_nc_Set_Form_Page`, so this file shares the same page setup path as initial posting.

## Risks
- Posted page changes are tightly coupled to validation and hook success; any invalid current field blocks the page switch.
- Unposted page changes update `current` immediately, which means page selection affects later posting behavior before any visual state exists.

## Test/Build Signals
- Useful checks are invalid page rejection, blocked transitions on invalid field data, hook ordering around page changes, and correct first-active-field selection when the form is not posted.
