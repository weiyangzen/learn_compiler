# Research: sources/gcc/libgcc/config/gcn/amdgcn_veclib.h

## Purpose
This header is a macro toolkit for writing vectorized math/runtime code on AMD GCN, especially for converting scalar algorithms into SIMD forms over wide vector lanes.

## Important APIs/Data Structures
- Defines `vector_union` spanning many vector types.
- Core helper macros include `VGPR_CAST`, `PACK_SI_PAIR`, `UNPACK_*`, `VECTOR_MERGE`, `VECTOR_COND_MOVE`, `VECTOR_IF`/`ELSEIF`/`ELSE`, `VECTOR_WHILE`, `VECTOR_INIT`, and the `DEF_VARIANT*` generators.
- Uses mask-manipulation helpers like `COND_TO_BITMASK` and `ALL_ZEROES_P`.

## Control Flow
- There are no functions, but the macros encode structured control flow for vector predicates by tracking active-lane masks and merging results conditionally.
- Packing/unpacking helpers use inline asm to move data between vector register views without scalarizing.

## Dependencies
- Depends on AMD GCN vector types, inline-asm constraints, and builtins such as `__builtin_convertvector`.
- The `CDNA3_PLUS` macro gates some behavior by architecture generation.

## Integration Points
- Intended for inclusion by AMD GCN vector math/runtime implementations elsewhere in libgcc or related libraries.
- Bridges algorithm authors from scalar-style control flow to lane-masked vector execution.

## Risks
- Macro misuse can silently produce lane-mask bugs that are hard to debug.
- The header assumes specific vector widths and register movement semantics, so portability is intentionally narrow.

## Test/Build Signals
- Successful compilation of vectorized runtime code is the first signal.
- Correctness needs lane-sensitive tests, especially for control-flow-heavy macros and pack/unpack helpers.
