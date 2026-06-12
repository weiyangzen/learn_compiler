# Research: sources/cmake/Source/CursesDialog/form/fld_arg.c

## Purpose
Implements the field-type argument registration and retrieval helpers for the bundled form library. It lets custom `FIELDTYPE` instances carry type-specific argument constructors and destructors.

## Important APIs/Data Structures
`set_fieldtype_arg(...)` stores `makearg`, `copyarg`, and `freearg` function pointers on a `FIELDTYPE` and marks `_HAS_ARGS` in `status`. `field_arg(...)` returns the `arg` pointer stored on a `FIELD`.

## Control Flow
`set_fieldtype_arg(...)` validates that both the type and `make_arg` callback exist, updates the type metadata, and returns an ETI status code. `field_arg(...)` simply normalizes null fields to the default field and returns the stored argument pointer.

## Dependencies
Depends on `form.priv.h`, especially `Normalize_Field`, `_HAS_ARGS`, and the `FIELDTYPE`/`FIELD` layouts. It participates in the broader type lifecycle implemented in `fld_def.c` and `fld_newftyp.c`.

## Integration Points
Custom field types created by `new_fieldtype(...)` or linked field types can use this registration path so later `set_field_type(...)` calls can materialize arguments. Retrieval through `field_arg(...)` exposes the resolved type-specific payload to validation or choice code.

## Risks
The API allows `copy_arg` and `free_arg` to be null, which is convenient but pushes ownership correctness onto the caller. Incorrect callbacks can corrupt shared field-type argument state across duplicated or linked fields.

## Test/Build Signals
Build validation is straightforward. Useful runtime tests would create custom field types with allocated arguments, duplicate fields, and free them to confirm ownership callbacks behave as expected.
