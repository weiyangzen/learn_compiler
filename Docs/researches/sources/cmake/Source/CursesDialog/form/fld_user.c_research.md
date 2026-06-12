# Research: sources/cmake/Source/CursesDialog/form/fld_user.c

## Purpose
Implements generic user-pointer storage on `FIELD` objects.

## Important APIs/Data Structures
`set_field_userptr(FIELD*, void*)` stores an opaque pointer in `field->usrptr`. `field_userptr(const FIELD*)` retrieves it.

## Control Flow
The setter normalizes the field, overwrites the stored pointer, and always returns `E_OK`. The getter normalizes the field and returns the stored pointer.

## Dependencies
Depends on `form.priv.h` and the `FIELD` structure layout. There is no ownership or validation logic beyond null-field normalization.

## Integration Points
This is a critical bridge for the C++ layer: `cmCursesWidget` stores `this` in each field so `cmCursesMainForm` can recover the active widget from `current_field(...)`. Without this file, the polymorphic UI dispatch model would not work.

## Risks
Pointers are opaque and unmanaged, so stale or invalid user pointers can produce hard crashes in consumers. The API also copies user pointers in duplicated or linked fields, which can spread aliases unexpectedly.

## Test/Build Signals
`ccmake` heavily exercises this path because nearly every input dispatch and status-bar lookup starts from `field_userptr(...)`. Build verification is minimal, but runtime correctness here is essential.
