# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_gather_s32.c

## Purpose
This file tests signed 32-bit non-temporal gather loads. It verifies that both typed and overloaded gather intrinsics produce `ldnt1w` for vector-base, scalar-offset, scalar-index, and scalar-base plus u32-vector-offset forms.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` covers vector-base gathers returning `svint32_t` from `svuint32_t` base vectors.
- `TEST_LOAD_GATHER_SZ` covers scalar-base plus vector-offset gathers.
- The main types are `svint32_t`, `svuint32_t`, and `int32_t`.
- The tested APIs include `svldnt1_gather_u32base_s32`, `svldnt1_gather_offset_s32`, `svldnt1_gather_index_s32`, `svldnt1_gather_u32offset_s32`, and overloaded `svldnt1_gather_*` forms.

## Control Flow
The file is laid out as a flat suite of gather test functions. It starts with tied and untied vector-base cases, then covers scalar byte offsets and scaled indices, and ends with scalar-base plus vector-u32-offset cases, each matched against `ldnt1w` regexes.

## Dependencies
It depends directly on `test_sve_acle.h` and the DejaGnu body checker. The file is also skipped when `STREAMING_COMPATIBLE` is defined, matching the other gather tests.

## Integration Points
The file validates that signed 32-bit gather intrinsics share the same backend `ldnt1w` gather path as the float32 and unsigned 32-bit variants while preserving the correct ACLE surface names. The overloaded forms are an explicit integration point.

## Risks
Potential failures center on how the backend materializes immediate offsets and scales indices. The tied-versus-untied cases and the transition from `124` to `128` bytes are the most sensitive boundary checks.

## Test/Build Signals
The only build signal is the final non-ILP32 `check-function-bodies` pass, with the file skipped under `-DSTREAMING_COMPATIBLE`. Passing confirms the expected `ldnt1w` gather shapes for every case.
