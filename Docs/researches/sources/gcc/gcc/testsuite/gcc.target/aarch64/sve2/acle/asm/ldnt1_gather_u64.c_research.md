# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_gather_u64.c

## Purpose
This file tests unsigned 64-bit non-temporal gather loads over the full 64-bit gather API matrix. It verifies that GCC lowers the typed and overloaded APIs to `ldnt1d` for vector-base, scalar offset and index, and scalar-base plus signed or unsigned vector offset/index addressing.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` covers vector-base gathers returning `svuint64_t`.
- `TEST_LOAD_GATHER_SZ` covers scalar-base plus vector offset/index gathers with `svint64_t` or `svuint64_t`.
- The important types are `svuint64_t`, `svint64_t`, and `uint64_t`.
- The tested APIs include `svldnt1_gather_u64base_u64`, `svldnt1_gather_offset_u64`, `svldnt1_gather_index_u64`, `svldnt1_gather_s64offset_u64`, `svldnt1_gather_u64offset_u64`, `svldnt1_gather_s64index_u64`, `svldnt1_gather_u64index_u64`, and overloaded gather forms.

## Control Flow
The file begins with tied and untied vector-base gathers, proceeds through scalar byte offsets and scaled scalar indices, then covers scalar-base plus signed and unsigned vector offsets and indices. Each case is matched against `ldnt1d` plus any expected `mov` or `lsl` preparation.

## Dependencies
It depends on `test_sve_acle.h`, the DejaGnu body checker, and the skip rule for `STREAMING_COMPATIBLE`. There is no runtime execution path.

## Integration Points
This is the unsigned 64-bit counterpart to the signed and floating-point 64-bit gather files, and it validates the same backend gather machinery from a different ACLE API surface. The typed and overloaded APIs are checked together to ensure consistent lowering.

## Risks
Because the file spans many addressing forms, it is sensitive to backend rewriting of constant handling and index scaling. Offsets near `248` and `256` and the signed-versus-unsigned vector-index cases are the most likely to detect regressions or benign reshaping.

## Test/Build Signals
The file's result comes from the final non-ILP32 `check-function-bodies` pass, and it is skipped when `-DSTREAMING_COMPATIBLE` is defined. Passing means all expected `ldnt1d` gather bodies are still emitted.
