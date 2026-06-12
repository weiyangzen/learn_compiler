# Research: sources/cmake/Source/CursesDialog/form/fld_link.c

## Purpose
Implements shallow field duplication where the new field shares buffers with the original but owns independent display attributes and metadata.

## Important APIs/Data Structures
`link_field(FIELD*, int frow, int fcol)` allocates a new field, copies most metadata, points `buf` at the original field’s shared buffer block, inserts the new field into the source field’s circular `link` chain, and copies type metadata with `_nc_Copy_Type(...)`.

## Control Flow
After validation and allocation, the function initializes from `_nc_Default_Field`, splices the new node into the link ring, shares the source buffer pointer, copies geometry/attributes/options/user pointer, and returns the new field if type copying succeeds. Failure cleanup falls back to `free_field(...)`.

## Dependencies
Depends on `form.priv.h`, `_nc_Default_Field`, `_nc_Copy_Type(...)`, and the linked-buffer free semantics in `fld_def.c`.

## Integration Points
This API is useful when multiple on-screen fields should mirror the same underlying text. Its link-ring semantics are respected by `free_field(...)`, making it part of the core field-lifetime model.

## Risks
Shared buffers mean edits through one linked field affect all peers, while attributes remain separate. That can be powerful but also error-prone if callers assume full duplication instead of aliasing.

## Test/Build Signals
Runtime tests should confirm shared edits, independent display metadata, and correct teardown order for linked fields. Build validation hinges on the cross-file link-ring ownership contract.
