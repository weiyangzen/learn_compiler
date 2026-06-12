# Research: sources/cmake/Source/CursesDialog/form/fld_current.c

## Purpose
Implements current-field selection and lookup for posted and unposted forms. This file is central to safe field focus transitions in the bundled form state machine.

## Important APIs/Data Structures
The main APIs are `set_current_field(FORM*, FIELD*)`, `current_field(const FORM*)`, and `field_index(const FIELD*)`. It relies on form status flags like `_POSTED` and `_IN_DRIVER`, selectability checks, hook callbacks, and internal helpers such as `_nc_Internal_Validation(...)` and `_nc_Set_Form_Page(...)`.

## Control Flow
When a form is unposted, `set_current_field(...)` just updates `current` and `curpage`. When posted, it rejects hook-time changes, validates the current field before leaving it, runs field/form termination hooks, optionally switches pages, initializes the new field, and refreshes the current field display.

## Dependencies
Depends on `form.priv.h` for status flags, macros, and helper declarations. It is deeply coupled to the rest of the driver/posting machinery even though the relevant implementations are outside this subset.

## Integration Points
The C++ curses UI uses `set_current_field(...)` during deletion recovery and `current_field(...)`/`field_index(...)` constantly during rendering, status-bar updates, and navigation. Correct focus semantics are therefore foundational for `cmCursesMainForm`.

## Risks
Changing fields on a posted form is stateful and hook-sensitive, so invalid timing returns `E_BAD_STATE` or `E_INVALID_FIELD`. The code assumes `field->form` identity and selectability invariants are correct, which makes stale field pointers dangerous.

## Test/Build Signals
Runtime tests should cover moving between selectable and non-selectable fields, switching pages, and rejecting transitions during invalid states. Build success must include all internal helper symbols used here from the rest of the bundled form library.
