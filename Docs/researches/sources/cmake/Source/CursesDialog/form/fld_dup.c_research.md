# Research: sources/cmake/Source/CursesDialog/form/fld_dup.c

## Purpose
Implements deep duplication of a field, producing a new `FIELD` with copied attributes and copied buffer contents at a new screen position.

## Important APIs/Data Structures
The only public API is `dup_field(FIELD*, int frow, int fcol)`. It copies geometry, dynamic sizing fields, attributes, options, user pointer, field type metadata, and the entire field-buffer block.

## Control Flow
After validating the source field and new coordinates, the function allocates a fresh field initialized from `_nc_Default_Field`, copies the source metadata, deep-copies the field-type attachment via `_nc_Copy_Type(...)`, allocates a new buffer, and copies raw contents with `memcpy`.

## Dependencies
Depends on `form.priv.h`, `_nc_Default_Field`, `Total_Buffer_Size`, and `_nc_Copy_Type(...)`. Failure cleanup relies on `free_field(...)` from `fld_def.c`.

## Integration Points
This API is part of the public bundled form layer and could be used by higher-level form clients needing replicated layout elements. In the listed C++ code it is not called directly, but it shares semantics with the field construction primitives those classes use.

## Risks
The user pointer is copied verbatim, so duplicated fields may alias application-owned payload unexpectedly. Since field buffers are deep-copied but user/type-associated external state may not be, caller assumptions about isolation must be explicit.

## Test/Build Signals
Runtime tests should verify that edits to the duplicate do not alter the original buffer, while shared user-pointer semantics remain as documented by behavior. Build validation is simple because the function is self-contained.
