# Research: sources/cmake/Source/CursesDialog/form/frm_post.c

## Purpose
`frm_post.c` owns form lifetime on screen: posting initializes the visual representation and callbacks, while unposting tears it down and clears the posted state.

## Important APIs/Data Structures
- Exported APIs: `post_form`, `unpost_form`.
- Uses `FORM::status`, `FORM::field`, `FORM::rows`, `FORM::cols`, `FORM::curpage`, `FORM::current`, and `FORM::w`.

## Control Flow
- `post_form` validates the form, rejects already posted or unconnected forms, checks that the target subwindow is large enough, temporarily invalidates `curpage`, calls `_nc_Set_Form_Page` to build page state and install the current field, marks the form as posted, runs `forminit` then `fieldinit`, and refreshes the active field.
- `unpost_form` validates the form, rejects unposted or re-entrant calls, runs `fieldterm` then `formterm`, erases the effective form window, destroys `form->w`, and clears `_POSTED`.

## Dependencies
- Includes `form.priv.h`.
- Uses `Get_Form_Window`, `getmaxyx`, `werase`, `delwin`, `_nc_Set_Form_Page`, `_nc_Refresh_Current_Field`, and `Call_Hook`.

## Integration Points
- `_nc_Set_Form_Page` in `frm_driver.c` performs the real display of visible fields and current-field creation.
- Hook storage is provided by `frm_hook.c`.
- Effective window selection comes from `frm_win.c` / `frm_sub.c`.

## Risks
- `post_form` forces page reinitialization by setting `curpage = -1`; that works only because `_nc_Set_Form_Page` treats page changes by value, so the coupling is implicit.
- `unpost_form` destroys only `form->w`; correctness depends on current-field windows having been allocated exactly as the driver expects.
- Hook code runs while the object is transitioning between states, so application misuse can still influence initialization/teardown ordering.

## Test/Build Signals
- Strong runtime signal: form dimensions must fit the target window or `E_NO_ROOM` is returned.
- Regression checks should cover repeated post/unpost cycles, hook ordering, and proper cleanup of the active field window.
