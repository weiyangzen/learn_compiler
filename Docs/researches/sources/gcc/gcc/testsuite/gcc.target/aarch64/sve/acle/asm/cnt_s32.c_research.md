# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/cnt_s32.c

## Purpose
This file verifies that AArch64 SVE ACLE per-element count intrinsics for signed 32-bit lanes lower to `cnt` on the correct element width and preserve the intended merge, zeroing, or passthrough behavior.

## Important APIs/data structures
Macro harnesses: `TEST_DUAL_Z`.
ACLE entry points: `svcnt_s32_m`, `svcnt_m`, `svcnt_s32_z`, `svcnt_z`, `svcnt_s32_x`, `svcnt_x`.
Type surface: `svuint32_t`, `svint32_t`.

## Control flow
This file is a linear series of wrappers with no runtime branches. It checks merge (`_m`), zeroing (`_z`), and passthrough (`_x`) forms of `cnt` so the compiler must preserve the expected destination setup for each form.

## Dependencies
The file includes `test_sve_acle.h`, which supplies the local `TEST_*` wrapper macros and the surrounding ACLE test scaffolding. Its `dg-final` `check-function-bodies` directive with `-DCHECK_ASM` ties the file into the GCC DejaGnu compile-and-scan pipeline rather than any runtime execution path.

## Integration points
This file connects the ACLE count-family intrinsics to backend `cnt` emission at the correct element width and predicate mode. Where present, the `svptrue` case also links predicate-construction intrinsics into the same lowering path.

## Risks
The main risks are lane-width mismatches and incorrect destination setup, especially when the backend has to preserve source values across predicated `cnt` emission.

## Test/build signals
Expected assembly signals include `cnt`, `movprfx` plus a trailing `ret` in every wrapper. `movprfx` should only appear in the untied or zeroing setups called out by the regex comments.
