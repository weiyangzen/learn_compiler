# Research: sources/cmake/Source/CursesDialog/form/fld_ftlink.c

## Purpose
Implements composition of two field types into a linked “logical OR” type. This allows a field to validate against either operand type.

## Important APIs/Data Structures
`link_fieldtype(FIELDTYPE* type1, FIELDTYPE* type2)` allocates a new `FIELDTYPE`, copies `_nc_Default_FieldType`, sets `_LINKED_TYPE`, propagates `_HAS_ARGS` and `_HAS_CHOICE` if either operand has them, and increments operand reference counts.

## Control Flow
The function validates both input types, allocates a composite type, initializes its metadata, points `left` and `right` at the operands, and updates reference counts. On failure it sets ETI error codes via `SET_ERROR`.

## Dependencies
Depends on `form.priv.h`, `_nc_Default_FieldType` from `fld_newftyp.c`, and linked-type status semantics used by argument-copy/free routines in `fld_def.c`.

## Integration Points
Any higher-level code creating composite validation rules depends on this API. The type-copy and type-free helpers in other files inspect `_LINKED_TYPE`, so this file is part of a broader field-type ownership protocol.

## Risks
Reference counting is manual; leaks or premature frees become possible if callers misunderstand who owns linked types. The “OR” semantics are encoded structurally here but enforced elsewhere, so debugging behavior can span multiple files.

## Test/Build Signals
Useful runtime tests would build two simple field types, link them, assign them to fields, and verify both validation and cleanup paths. Build success confirms the internal type-layout contract is intact.
