# Research: sources/cmake/Source/CursesDialog/form/fld_def.c

## Purpose
Provides default field initialization, field construction/destruction, and the internal machinery for copying and freeing field-type argument state. It is the core allocation unit for the bundled form library’s `FIELD` objects.

## Important APIs/Data Structures
Defines `default_field` and `_nc_Default_Field`, plus internal helpers `_nc_Make_Argument`, `_nc_Copy_Argument`, `_nc_Free_Argument`, `_nc_Copy_Type`, and `_nc_Free_Type`. Public APIs are `new_field(...)` and `free_field(...)`.

## Control Flow
`new_field(...)` validates dimensions and offsets, allocates a field, copies defaults, initializes geometry, clones the default field type metadata, allocates the field buffers, fills them with blanks, and inserts null terminators between logical buffers. `free_field(...)` rejects connected fields, handles the special case of linked/shared-buffer fields, releases type arguments, and frees storage.

## Dependencies
Depends on `form.priv.h` macros like `Total_Buffer_Size`, field/type structures, and error-reporting helpers. It also relies on malloc/free, assertions, and the type-argument callbacks registered through other form files.

## Integration Points
Every C++ widget constructor ultimately calls `new_field(...)` through `cmCursesWidget`. Linked and duplicated fields from `fld_link.c` and `fld_dup.c` reuse the internal type-copy/free helpers defined here.

## Risks
Allocation failure paths are manual and pointer-heavy, so ownership correctness is delicate. Shared-buffer field chains complicate `free_field(...)`, and mistakes around the `link` ring can leak or double-manage the backing buffer.

## Test/Build Signals
Strong runtime coverage would include normal creation, multiple buffers, linked fields, duplicated fields, and freeing disconnected objects. The entire curses UI effectively smoke-tests `new_field(...)` because every widget depends on it.
