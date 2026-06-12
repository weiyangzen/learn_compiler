# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vshuffle.inc

## Purpose
Implements the shared two-vector shuffle harness used by a concrete AdvSIMD test source, including the split-result buffer logic needed for intrinsics that store interleaved output chunks. Top intent comments: none. Declared `dg-do` modes: none.

## Important APIs/data structures
Functions or generated entry points visible in this file: DECL_VSHUFFLE, VECT_ARRAY_TYPE, VECT_ARRAY_VAR, VECT_VAR_DECL, TEST_VSHUFFLE, memcpy, TEST_EXTRA_CHUNK, DECL_VARIABLE_ALL_VARIANTS, DECL_ALL_VSHUFFLE, MFLOAT8_ONLY, TEST_MACRO_ALL_VARIANTS_2_5, TEST_ALL_VSHUFFLE, and 7 more. Expected-result tables or anchors: result_bis. Preprocessor controls shaping the test body: FNNAME1, FNNAME, DECL_VSHUFFLE, TEST_VSHUFFLE, TEST_EXTRA_CHUNK, DECL_ALL_VSHUFFLE, TEST_ALL_VSHUFFLE, TEST_VSHUFFLE_FP16, TEST_ALL_EXTRA_CHUNKS, CHECK_RESULTS_VSHUFFLE, CHECK_RESULTS_VSHUFFLE_FP16.

## Control flow
This fragment supplies reusable execution flow rather than a standalone test. Callers include it after defining macros, and the generated function performs setup, intrinsic execution, and result checks. Visible structured control in this file includes 9 `if` branch(es), 1 explicit `return` path(s).

## Dependencies
Direct includes: none. Required effective targets: none. Extra compiler or target options: none. Local include fragments named by this file: none. Cross-file dependencies that are also part of this work item: none. Most runtime tests additionally depend on the GCC DejaGnu harness and on helper macros from `arm-neon-ref.h` / `compute-ref-data.h` for vector declarations, loads, result buffers, and comparison routines.

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives, target feature gates, and the standard AdvSIMD helper headers. Its key integration point is macro-based inclusion from sibling test sources, which specialize the shared harness without duplicating the control path. Skip or xfail conditions visible here: none. `dg-final` assertions visible here: none.

## Risks
Because this file is a shared include fragment, a change here can fan out to multiple test sources at once, making regressions broader and harder to localize.

## Test/build signals
Primary harness mode: none. Effective-target gates: none. Extra build flags: none. The file contains 0 `dg-final` checks, 0 expected warning directives, and 0 expected error directives. This file is not typically run standalone; success comes from includers compiling or running successfully with the generated harness body.
