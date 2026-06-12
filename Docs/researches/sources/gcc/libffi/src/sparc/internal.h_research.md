# Research: sources/gcc/libffi/src/sparc/internal.h

## Purpose
This internal header defines SPARC return-class constants and flag bits shared by the SPARC C backends and the `v8.S`/`v9.S` assembly shims.

## Important APIs/data structures
- Return-class constants:
  - `SPARC_RET_VOID`
  - `SPARC_RET_STRUCT`
  - `SPARC_RET_UINT8`, `SPARC_RET_SINT8`
  - `SPARC_RET_UINT16`, `SPARC_RET_SINT16`
  - `SPARC_RET_UINT32`
  - `SP_V9_RET_SINT32`, `SP_V8_RET_CPLX16`
  - `SPARC_RET_INT64`, `SPARC_RET_INT128`
  - `SPARC_RET_F_1`, `SPARC_RET_F_2`, `SPARC_RET_F_4`, `SPARC_RET_F_6`, `SPARC_RET_F_8`
  - `SP_V9_RET_F_3`, `SP_V8_RET_CPLX8`
- Flag bits:
  - `SPARC_FLAG_RET_MASK`
  - `SPARC_FLAG_RET_IN_MEM`
  - `SPARC_FLAG_FP_ARGS`
  - `SPARC_SIZEMASK_SHIFT`

## Control flow
No runtime logic exists. The constants provide compact encodings for both return shape and extra metadata such as hidden-memory returns and packed size masks for struct/complex cases.

## Dependencies
- Included by both SPARC C backends and both assembly stubs.

## Integration points
- `cif->flags` is constructed out of these constants in `ffi.c` and `ffi64.c`.
- `v8.S` and `v9.S` use the return constants as jump-table indexes and mask bits.
- SPARC64 struct-return helpers pack size/floating-field masks into the upper bits using `SPARC_SIZEMASK_SHIFT`.

## Risks
- The same namespace mixes v8-only and v9-only meanings for some values; maintainers must know which backend is consuming which constant.
- Assembly dispatch relies on these numbers being stable and dense enough for fixed-entry jump tables.

## Test/build signals
- The presence of separate v8/v9 aliases is a cue that architecture-width-specific tests are required.
- The flag-mask constants show that SPARC backends encode more than a simple type ID in `cif->flags`.
