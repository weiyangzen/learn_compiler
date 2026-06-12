# Research: sources/cmake/Source/CursesDialog/cmCursesWidget.cxx

## Purpose
Implements the common low-level field wrapper for all curses widgets. It allocates the underlying form field, registers the widget pointer as field user data, and provides shared movement and value-buffer helpers.

## Important APIs/Data Structures
The constructor calls `new_field(...)`, `set_field_userptr(...)`, and `field_opts_off(..., O_AUTOSKIP)`. Shared methods are the destructor, `Move(...)`, `SetValue(...)`, and `GetValue()`. State lives in `Type`, `Value`, `Field`, and `Page`.

## Control Flow
Construction allocates a disconnected form field and stores `this` in the user pointer so form callbacks can recover the owning C++ widget. `Move(...)` repositions the field and sets page boundaries, while destruction frees the field if it still exists.

## Dependencies
Depends on the bundled form library for field allocation, movement, page flags, buffer updates, and user-pointer storage. It also relies on `cmCursesWidget.h` for member definitions.

## Integration Points
Every specialized widget in this subset inherits from this implementation. `cmCursesMainForm` uses `field_userptr(current_field(...))` to cast back to `cmCursesWidget` and dispatch input or status-bar behavior polymorphically.

## Risks
The constructor does not check whether `new_field()` returned `nullptr`, so subsequent calls assume field allocation succeeded. The dual storage of `Value` and the actual field buffer also introduces possible divergence for subclasses that override `GetValue()`.

## Test/Build Signals
Correctness is exercised transitively by every widget and form. Useful runtime checks include field movement across pages, safe teardown of temporary forms, and valid `field_userptr` round-tripping.
