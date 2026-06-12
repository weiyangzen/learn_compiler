# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_gather_u32.c

## Purpose
This file tests unsigned 32-bit non-temporal gather loads. It checks that the typed and overloaded gather APIs emit `ldnt1w` for vector-base, scalar offset, scalar index, and scalar-base plus u32-vector-offset forms.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` covers vector-base gathers returning `svuint32_t`.
- `TEST_LOAD_GATHER_SZ` covers scalar-base plus vector-offset gathers.
- The key types are `svuint32_t` and `uint32_t`.
- The tested APIs include `svldnt1_gather_u32base_u32`, `svldnt1_gather_offset_u32`, `svldnt1_gather_index_u32`, `svldnt1_gather_u32offset_u32`, and the overloaded gather forms.

## Control Flow
The file is a straight-line set of macro-generated functions. It starts with tied and untied vector-base gathers, then covers scalar byte offsets, scaled scalar indices, and finally scalar-base plus vector-u32-offset cases, each checked against `ldnt1w` regex patterns.

## Dependencies
The file depends on `test_sve_acle.h` and on the DejaGnu body checker. Like the other gather tests, it is skipped under `STREAMING_COMPATIBLE`.

## Integration Points
This file validates that the unsigned 32-bit gather surface shares the same backend gather lowering path as the float32 and signed 32-bit variants, while keeping the unsigned ACLE naming and overload behavior intact.

## Risks
Immediate materialization and index-scaling choices can cause regex churn even when semantics do not change. Boundary offsets such as `124` and `128` and tied versus untied vector bases are the most informative stress points.

## Test/Build Signals
Success is determined by the final non-ILP32 `check-function-bodies` pass, with the file skipped when `-DSTREAMING_COMPATIBLE` is active. Passing means all expected `ldnt1w` gather forms still appear.
