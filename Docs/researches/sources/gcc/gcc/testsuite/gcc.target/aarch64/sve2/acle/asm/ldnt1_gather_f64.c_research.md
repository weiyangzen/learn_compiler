# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_gather_f64.c

## Purpose
This file tests non-temporal float64 gather loads with the broadest addressing matrix in the work item. It verifies `ldnt1d` lowering for vector-base gathers, scalar offset and index forms, and scalar-base plus signed or unsigned 64-bit vector offset/index forms.

## Important APIs/Data Structures
- `TEST_LOAD_GATHER_ZS` covers vector-base gathers that return `svfloat64_t` from `svuint64_t` base vectors.
- `TEST_LOAD_GATHER_SZ` covers scalar-base plus vector offset or index gathers with `svint64_t` or `svuint64_t`.
- The key types are `svfloat64_t`, `svuint64_t`, `svint64_t`, and `float64_t`.
- The tested APIs include `svldnt1_gather_u64base_f64`, `svldnt1_gather_offset_f64`, `svldnt1_gather_index_f64`, `svldnt1_gather_s64offset_f64`, `svldnt1_gather_u64offset_f64`, `svldnt1_gather_s64index_f64`, `svldnt1_gather_u64index_f64`, and their overloaded forms.

## Control Flow
The file starts with tied and untied vector-base cases, then walks through scalar byte offsets, scaled scalar indices, scalar-base plus signed and unsigned vector offsets, and scalar-base plus signed and unsigned vector indices. Each block pairs a typed intrinsic with the overloaded synonym and checks whether the backend emits `ldnt1d`, `mov`, or `lsl` in the expected places.

## Dependencies
It depends on `test_sve_acle.h` for the gather macros and is guarded by a `dg-skip-if` for `STREAMING_COMPATIBLE`. The test outcome depends on `check-function-bodies` rather than runtime execution.

## Integration Points
This is the richest integration test in the group because it spans multiple gather API families and both signed and unsigned vector-index domains. It validates that the ACLE overload layer, gather address scaling, and backend `ldnt1d` selection stay aligned across all those shapes.

## Risks
There is a lot of code-shape sensitivity here: constant folding thresholds, whether indices are scaled with `lsl`, and how tied operands are represented can all shift. Boundary cases such as offsets `248` and `256` and the signed/unsigned vector-index forms are the most likely to break if the backend rewrites gather lowering.

## Test/Build Signals
The file is a body-check test skipped for `-DSTREAMING_COMPATIBLE` and validated on non-ILP32 targets. Passing means every named case still matches the expected `ldnt1d` gather pattern and associated `mov` or `lsl` scaffolding.
