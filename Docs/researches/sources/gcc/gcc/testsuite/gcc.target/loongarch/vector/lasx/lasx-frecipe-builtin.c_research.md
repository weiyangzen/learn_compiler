# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-frecipe-builtin.c

## Purpose
This file is a focused builtin smoke test for the reciprocal-estimate and reciprocal-square-root-estimate LASX instructions. It ensures GCC exposes and lowers the four `frecipe`/`frsqrte` builtins correctly.

## Important APIs/Data Structures
- `<lasxintrin.h>` supplies `v8f32` and `v4f64`.
- Wrapper functions `__lasx_xvfrecipe_s`, `__lasx_xvfrecipe_d`, `__lasx_xvfrsqrte_s`, and `__lasx_xvfrsqrte_d`.
- Underlying builtin entry points are `__builtin_lasx_xvfrecipe_*` and `__builtin_lasx_xvfrsqrte_*`.

## Control Flow
Each wrapper is a single return statement that forwards one vector argument to one builtin. There is no runtime logic; the test exists so assembler scanning can tie each function name to a specific LASX mnemonic.

## Dependencies
- `<lasxintrin.h>`.
- `-mlasx -mfrecipe`, because these instructions are not available under plain LASX alone.
- GCC testsuite assembler scanning.

## Integration Points
- Validates builtin declarations in the intrinsic header and builtin lowering in the backend.
- Helps separate issues in special `mfrecipe` instruction gating from general LASX enablement.

## Risks
- The file confirms instruction emission, not numerical estimate quality.
- It only covers direct builtin calls, so optimizer-generated reciprocal estimate sequences are tested elsewhere.

## Test/Build Signals
- Compile-only test with four `scan-assembler-times` checks.
- Each wrapper must emit its matching mnemonic exactly once: `xvfrecipe.s`, `xvfrecipe.d`, `xvfrsqrte.s`, and `xvfrsqrte.d`.
