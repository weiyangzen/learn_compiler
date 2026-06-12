# Research: sources/cmake/Source/CursesDialog/form/fld_attr.c

## Purpose
Implements setters and getters for field foreground and background attributes in the bundled form library. It is the bridge between field metadata and on-screen curses attribute synchronization.

## Important APIs/Data Structures
Macro-generated functions provide `set_field_fore`, `field_fore`, `set_field_back`, and `field_back`. Setters validate that the attribute is either `A_NORMAL` or a subset of `A_ATTRIBUTES`, then call `_nc_Synchronize_Attributes(...)` if a change occurred.

## Control Flow
Each setter normalizes the field, checks attribute validity, compares against the existing stored value, updates if changed, and delegates actual redraw/state propagation to `_nc_Synchronize_Attributes`. Getters mask the stored value with `A_ATTRIBUTES` before returning it.

## Dependencies
Depends on `form.priv.h`, curses attribute constants, and the internal synchronization routine declared there. It works with the `fore` and `back` members of `FIELD`.

## Integration Points
C++ widgets such as `cmCursesStringWidget`, `cmCursesPathWidget`, and `cmCursesOptionsWidget` call these APIs to colorize their backing fields. Any successful attribute change should propagate immediately if the field is on a posted form.

## Risks
Because the API accepts only attribute bits, incorrect caller expectations around color-pair composition or non-attribute bits can produce `E_BAD_ARGUMENT`. Synchronization correctness also depends on `_nc_Synchronize_Attributes(...)`, which lives outside this subset.

## Test/Build Signals
Manual UI tests should confirm that field colors and standout attributes change visually when widgets configure them. Build success validates the macro-generated API surface expected by the C++ layer.
