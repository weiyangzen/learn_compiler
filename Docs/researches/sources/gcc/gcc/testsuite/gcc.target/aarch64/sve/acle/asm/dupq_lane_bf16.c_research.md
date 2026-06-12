# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/dupq_lane_bf16.c

## Purpose
Checks quad-lane broadcast duplication in `dupq_lane_bf16.c`. The file verifies that `svdupq_lane_bf16` and overloaded `svdupq_lane` select a lane from the low 128-bit quad view of an SVE vector and duplicate that quad segment with a direct `dup z?.q, z?.q[lane]`.

## Important APIs/data structures
Uses `TEST_UNIFORM_Z` around `svdupq_lane_bf16` and `svdupq_lane`. The important structure is the source SVE vector interpreted in 128-bit `q` chunks, with only lane indices 0 through 3 exercised because they address positions within that quad view.

## Control flow
Every file contains five wrappers: tied lane 0, untied lane 0, then immediate lanes 1, 2, and 3. There are no dynamic-index fallbacks here; each case expects the dedicated quad-lane `dup` form.

## Dependencies
All files include `test_sve_acle.h`, which defines `INVOKE` and the `TEST_*` macro wrappers used to build callable test functions in both `TEST_FULL` and overload modes. The leading `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the block comments become assembly regex expectations checked by the GCC testsuite harness. Unlike the broader `dup_lane_*` files, these tests stay entirely in the `q` lane namespace and therefore avoid `tbl`-based fallback logic.

## Integration points
They validate the specialized ACLE API for duplicating an entire 128-bit lane pattern out of an SVE vector. This is adjacent to, but distinct from, scalar lane duplication and NEON bridge duplication.

## Risks
The main failure modes are incorrect lane numbering in the quad view, accidental lowering through the scalar-lane path, or redundant copies in the untied case. Because the files are tiny, any backend regression is highly visible.

## Test/build signals
Compile-only asm regression test using `check-function-bodies` on five generated functions per file.
