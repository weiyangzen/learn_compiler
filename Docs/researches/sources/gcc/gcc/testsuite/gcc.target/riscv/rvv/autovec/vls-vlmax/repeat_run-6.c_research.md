# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/repeat_run-6.c

## Purpose
This runtime test validates repetition built from global scalars in `repeat-6.c`. It confirms that the outputs alternate between the globals `a = -33` and `b = -123`.

## Important APIs/Data Structures
The file includes `repeat-6.c`, which defines both the global byte variables and the `vnx2qi` through `vnx128qi` repetition helpers. Output buffers are plain byte arrays.

## Control Flow
`main` calls each helper without scalar parameters, then loops over the output lanes. Even lanes must equal `-33` and odd lanes must equal `-123`.

## Dependencies
Dependencies are `repeat-6.c`, GCC vector memory layout, and RVV runtime execution. Source inclusion brings in both data and helper functions.

## Integration Points
This file is the semantic partner to the compile-only global-source repetition test. It ensures that reading from globals instead of parameters does not alter the observable repeated pattern.

## Risks
Because the expected values come from globals defined in the included file, changing those globals without updating the checks would break the test. It still covers only byte vectors and one alternating pattern.

## Test/Build Signals
The test passes when every helper output alternates exactly between `-33` and `-123`. Any wrong lane triggers `__builtin_abort`.
