# Research: sources/cmake/Source/CursesDialog/form/frm_driver.c

## Purpose
`frm_driver.c` is the core of the form subsystem. It owns request dispatch (`form_driver`), screen-to-buffer synchronization, validation, cursor movement, field/page navigation, editing, scrolling, and buffer mutation. Most other form modules are thin setters/getters around state that this file actually interprets.

## Important APIs/Data Structures
- Exported APIs: `_nc_Position_Form_Cursor`, `_nc_Refresh_Current_Field`, `_nc_Synchronize_Attributes`, `_nc_Synchronize_Options`, `_nc_Set_Current_Field`, `_nc_Internal_Validation`, `_nc_First_Active_Field`, `_nc_Set_Form_Page`, `form_driver`, `set_field_buffer`, `field_buffer`.
- Core structs used but not defined here: `FORM`, `FIELD`, `FIELDTYPE`, `TypeArgument`, `WINDOW`.
- Internal dispatch table: `Binding_Info bindings[]` maps `REQ_*` codes to low-level handlers plus a high-bit class id (`ID_PN`, `ID_FN`, `ID_IFN`, etc.).
- Key state bits manipulated here include `_WINDOW_MODIFIED`, `_FCHECK_REQUIRED`, `_OVLMODE`, `_NEWTOP`, `_MAY_GROW`, `_CHANGED`, `_POSTED`.
- Buffer address macros such as `Address_Of_Nth_Buffer`, `Address_Of_Current_Position_In_Buffer`, and geometry predicates like `Is_Scroll_Field`, `Has_Invisible_Parts`, and `Justification_Allowed` are central to almost every path.

## Control Flow
- `form_driver` first rejects invalid/unposted/re-entrant forms, classifies the input as a library request or printable data, executes the matching low-level handler, then always refreshes the current field before returning.
- Request handlers are grouped behind generic wrappers:
  - `Page_Navigation` validates the current field, runs field/form term hooks, changes page, then runs init hooks.
  - `Inter_Field_Navigation` validates, runs field term/init hooks, and swaps current fields.
  - `Field_Editing` enforces `O_EDIT`, applies newline/backspace overload behavior, and marks the window dirty.
  - `Vertical_Scrolling` and `Horizontal_Scrolling` gate requests by field shape.
- Validation runs through `_nc_Internal_Validation`, which synchronizes the window into the field buffer, checks `FIELDTYPE` validators recursively through `Check_Field`, clears `_FCHECK_REQUIRED`, marks the field changed, and propagates to linked fields.
- Rendering is split between buffer/window conversion helpers, `Synchronize_Field`, `Display_Or_Erase_Field`, and `_nc_Refresh_Current_Field`, which handles derived windows versus separate pads for invisible/scrolling fields.
- Dynamic growth is encapsulated in `Field_Grown`, which resizes buffers, optionally replaces the active field pad, and propagates new shared buffer pointers to linked fields.

## Dependencies
- Includes `form.priv.h` and relies heavily on ncurses window APIs such as `copywin`, `derwin`, `newpad`, `winnstr`, `winsnstr`, `winsdelln`, `wcursyncup`, `wsyncup`, `untouchwin`, and line-touch tracking.
- Depends on status/utility macros supplied by private headers, plus the `FIELDTYPE` callback contract (`fcheck`, `ccheck`, `next`, `prev`).
- Uses standard C helpers like `malloc`, `free`, `memcpy`, `memset`, `strlen`, `isprint`, `isalnum`, and `assert`.

## Integration Points
- `post_form` and `set_form_page` delegate to `_nc_Set_Form_Page`.
- `frm_opts.c`, `frm_hook.c`, `frm_sub.c`, `frm_win.c`, and related setters mutate flags and pointers that this file interprets during dispatch.
- All built-in field types in `fty_*.c` plug into `Check_Char`, `Check_Field`, `Next_Choice`, and `Previous_Choice`.
- `set_field_buffer` is the write-side API used both by applications and by validators such as enum/numeric types to normalize buffer contents.

## Risks
- `Adjust_Cursor_Position` computes `curcol` with `field->cols * form->currow` instead of `field->dcols * form->currow`; for scrolled or grown fields this looks inconsistent with the rest of the addressing logic.
- `FE_Delete_Word` passes `s - After_End_Of_Data(...)` as the count to `waddnstr`, which appears reversed and may produce a negative length or truncated copy.
- `set_field_buffer` assumes zero-terminated input for growable fields and may resize aggressively based on row/column heuristics rather than exact needed capacity.
- The module is deeply stateful: refresh, validation, and editing all mutate shared `FORM`/`FIELD` status bits, so regressions are likely if one path forgets to synchronize or clear flags.
- Hook execution is interleaved with navigation and posting; unexpected application hook behavior can affect driver state even though `_IN_DRIVER` guards against some re-entrancy.

## Test/Build Signals
- Build sensitivity is high: the file includes compatibility declarations for missing curses prototypes and contains several compile-time behavior switches (`FRIENDLY_PREV_NEXT_WORD`, `FIX_FORM_INACTIVE_BUG`, `GROW_IF_NAVIGATE`, `USE_DIV_T`).
- Runtime correctness depends on ncurses pad/window semantics, linked-field sharing, and request constants matching the `bindings[]` table.
- There are many assertions but no local tests here; the main verification signal is successful compilation against the expected curses private headers and stable behavior across posting, editing, validation, scrolling, and page/field switching paths.
