# Research: sources/cmake/Source/CursesDialog/form/fld_newftyp.c

## Purpose
Defines the default field-type object and implements allocation/freeing of custom field types for the bundled form library.

## Important APIs/Data Structures
The file defines `default_fieldtype` and exposes `_nc_Default_FieldType`. Public APIs are `new_fieldtype(...)` and `free_fieldtype(FIELDTYPE*)`.

## Control Flow
`new_fieldtype(...)` requires at least one of `field_check` or `char_check`, allocates a fresh type, copies defaults, and stores the validation callbacks. `free_fieldtype(...)` rejects null, referenced, or resident types, decrements operand references for linked types, and then frees the structure.

## Dependencies
Depends on `form.priv.h`, especially `_LINKED_TYPE` and `_RESIDENT`, and on manual reference counting coordinated with `fld_ftlink.c` and field attachment logic in `fld_def.c`.

## Integration Points
This is the entry point for custom field validation logic in the bundled form layer. Other files augment the resulting type with arguments or choice callbacks, and fields reference these objects through their `type` pointers.

## Risks
Reference counting is manual and coarse, so freeing types safely requires discipline across all users. The distinction between resident builtin types and dynamic custom types is status-bit-based and easy to misuse.

## Test/Build Signals
Runtime testing should create, link, assign, and free custom field types to validate reference counting and error returns. Build signals include successful exposure of `_nc_Default_FieldType` to the rest of the form sources.
