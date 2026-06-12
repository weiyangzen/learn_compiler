# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1sb_gather_s32.c

## Purpose
This file tests the sign-extending non-temporal byte gather that produces 32-bit signed elements. It verifies that the ACLE `svldnt1sb_*` gather intrinsics lower to `ldnt1sb` for vector-base and scalar-base-plus-vector-offset forms.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` covers vector-base gathers returning `svint32_t` from `svuint32_t` base vectors.
- `TEST_LOAD_GATHER_SZ` covers scalar-base plus vector-u32-offset gathers from `int8_t` memory.
- The key types are `svint32_t`, `svuint32_t`, and `int8_t`.
- The tested APIs include `svldnt1sb_gather_u32base_s32`, `svldnt1sb_gather_offset_s32`, `svldnt1sb_gather_u32offset_s32`, and overloaded `svldnt1sb_gather_*` forms.

## Control Flow
The file is a short linear set of macro-generated functions. It starts with tied and untied vector-base cases, then covers scalar byte offsets including negative and boundary values, and ends with scalar-base plus vector-u32-offset forms, each checked for `ldnt1sb`.

## Dependencies
It depends on `test_sve_acle.h` for the gather test macros and is skipped under `STREAMING_COMPATIBLE`. The only validation mechanism is the DejaGnu `check-function-bodies` pass.

## Integration Points
This file is the only sign-extending gather case in the work item, so it specifically validates that the ACLE sign-extension family lowers to `ldnt1sb` rather than the zero-extending or same-width variants. The overloaded forms are checked against the typed forms in every case.

## Risks
The main fragile points are constant materialization for the byte offsets and the tied-versus-untied vector-base cases. Because sign extension is encoded in the mnemonic, any backend regression in instruction choice should be caught immediately by the regexes.

## Test/Build Signals
The file is skipped when `-DSTREAMING_COMPATIBLE` is active and otherwise validated by `check-function-bodies` on non-ILP32 targets. Passing means every case still emits the expected `ldnt1sb` gather body.
