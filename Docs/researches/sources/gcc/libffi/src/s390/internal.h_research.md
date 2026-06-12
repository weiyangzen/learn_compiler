# Research: sources/gcc/libffi/src/s390/internal.h

## Purpose
This internal header defines S/390-specific return-class constants and static trampoline geometry shared between the C backend and assembly glue.

## Important APIs/data structures
- Return-class constants consumed by `ffi.c` and `sysv.S`:
  - `FFI390_RET_DOUBLE`
  - `FFI390_RET_FLOAT`
  - `FFI390_RET_INT64`
  - `FFI390_RET_INT32`
  - `FFI390_RET_VOID`
  - `FFI390_RET_IN_MEM`
  - `FFI390_RET_STRUCT`
  - `FFI360_RET_MASK`
- Static-trampoline constants under `FFI_EXEC_STATIC_TRAMP`:
  - `FFI390_TRAMP_MAP_SHIFT`
  - `FFI390_TRAMP_MAP_SIZE`
  - `FFI390_TRAMP_SIZE`

## Control flow
There is no runtime logic. The return constants define a compact encoding where low bits choose the register return class and `FFI390_RET_IN_MEM` marks hidden-pointer returns. Static-trampoline constants fix a 4 KiB mapping and 16-byte slot size.

## Dependencies
- Included by `s390/ffi.c` and `s390/sysv.S`.
- Depends on optional `FFI_EXEC_STATIC_TRAMP`.

## Integration points
- `ffi_prep_cif_machdep` writes these return-class values into `cif->flags`.
- `ffi_call_SYSV` in assembly indexes its return dispatch table using these constants.
- Static trampoline mapping helpers in the C backend and the assembly `trampoline_code_table` must agree with the mapping constants.

## Risks
- The comment at the top is accurate: if these values change, `sysv.S` must change with them.
- The typographical split between `FFI360_RET_MASK` and the rest of the `FFI390_*` names is historical but easy to misread during maintenance.

## Test/build signals
- The header creates a hard contract with assembly dispatch tables.
- Static trampoline constants imply executable/writable dual-map testing when that feature is enabled.
