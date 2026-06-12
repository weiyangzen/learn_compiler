# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/dup_bf16.c

## Purpose
Covers scalar-to-vector duplication for bfloat16 values in `dup_bf16.c` across plain, merge-predicated, zeroing, and don’t-care forms. The file checks that the compiler uses direct BF16 register moves instead of synthesizing wider-element workarounds.

## Important APIs/data structures
Uses `svdup_n_bf16`, `svdup_bf16`, and the `_m`, `_z`, `_x` variants through `TEST_UNIFORM_ZD`. The notable ABI detail is that the scalar source is passed as `d4`/`h4` in the macro-generated prototype.

## Control flow
Each function consists of one intrinsic call and return. The unpredicated and `_x` forms expect a single `mov z?.h, h4`; the `_m` form expects `movprfx` followed by a predicated move; the `_z` form expects an explicit zeroing/merge prefix before the predicated move.

## Dependencies
All files include `test_sve_acle.h`, which defines `INVOKE` and the `TEST_*` macro wrappers used to build callable test functions in both `TEST_FULL` and overload modes. The leading `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the block comments become assembly regex expectations checked by the GCC testsuite harness. `TEST_UNIFORM_ZD` is the harness dependency that forces the scalar argument into the floating-point register class needed for BF16 moves.

## Integration points
This sits at the boundary between ACLE BF16 scalar arguments and SVE vector duplication instructions, exercising predication-specific lowering paths that differ from integer dup tests.

## Risks
BF16 support is comparatively specialized, so backend regressions often appear first in register-class handling or in the distinction between `_m`, `_z`, and `_x`. An incorrect prefix sequence would change masked-lane semantics even if the scalar move itself stayed valid.

## Test/build signals
The test passes when each wrapper function compiles and its emitted instructions match the annotated regex under `check-function-bodies`.
