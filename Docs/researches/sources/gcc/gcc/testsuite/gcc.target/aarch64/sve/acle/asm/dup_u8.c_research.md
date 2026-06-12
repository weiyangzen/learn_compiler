# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/dup_u8.c

## Purpose
Covers 8-bit scalar duplication in `dup_u8.c` for the unsigned ACLE family. The file checks immediate constants, scalar-register sources, and the `_m`, `_z`, and `_x` forms, with special attention to the fact that many unsigned 8-bit literals are encoded as negative byte immediates in assembly.

## Important APIs/data structures
Uses `svdup_n_u8`, `svdup_u8`, and the suffix variants via `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZX`. The main data structures are an SVE byte vector and, for register forms, an 8-bit scalar argument arriving through `w0`.

## Control flow
The file is organized by predication mode: plain, merge, zeroing, then don’t-care. Within each mode it covers representative constant values and one live-register source. The expected regex demonstrates which values can use direct byte immediates and which values are represented through signed byte syntax.

## Dependencies
All files include `test_sve_acle.h`, which defines `INVOKE` and the `TEST_*` macro wrappers used to build callable test functions in both `TEST_FULL` and overload modes. The leading `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the block comments become assembly regex expectations checked by the GCC testsuite harness. Compared with wider dup files, there is no need for pool loads or wider temporary vectors because all interesting constants fit naturally in byte lanes.

## Integration points
These tests verify the simplest scalar duplication path in the SVE ACLE API, but they still matter because unsigned byte constants and predicated semantics are easy places for frontend/backend mismatches.

## Risks
Unsigned byte tests are fragile if reviewers expect source-level numerics to match asm syntax exactly; values like 255 lower as `#-1`. Predication bugs would show up as wrong `movprfx` usage or loss of `p0/m` versus `p0/z` semantics.

## Test/build signals
The file contributes only compile-time asm-shape coverage; each wrapper must match its regex under `check-function-bodies`.
