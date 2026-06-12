# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vrhadd.c

## Purpose
Provides a focused AdvSIMD runtime regression test with explicit expected bit patterns and a small execution harness built around the named intrinsic family. Top intent comments: none. Declared `dg-do` modes: none. Primary test label macros in this unit: VRHADD/VRHADDQ.

## Important APIs/data structures
Primary intrinsic selectors/macros: vrhadd. Functions or generated entry points visible in this file: VECT_VAR_DECL. Expected-result tables or anchors: expected. Preprocessor controls shaping the test body: INSN_NAME, TEST_MSG. Local include fragments referenced directly by the file: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/arm-neon-ref.h, sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/compute-ref-data.h, sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/binary_op_no64.inc.

## Control flow
The file is harness-oriented rather than algorithmic, with execution centered on one generated helper that runs setup, intrinsic calls, and checks.

## Dependencies
Direct includes: <arm_neon.h>, "arm-neon-ref.h", "compute-ref-data.h", "binary_op_no64.inc". Required effective targets: none. Extra compiler or target options: none. Local include fragments named by this file: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/arm-neon-ref.h, sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/compute-ref-data.h, sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/binary_op_no64.inc. Cross-file dependencies that are also part of this work item: none. Most runtime tests additionally depend on the GCC DejaGnu harness and on helper macros from `arm-neon-ref.h` / `compute-ref-data.h` for vector declarations, loads, result buffers, and comparison routines.

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives, target feature gates, and the standard AdvSIMD helper headers. The visible test label macro is `VRHADD/VRHADDQ`. It composes the final translation unit with local fragments `sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/arm-neon-ref.h, sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/compute-ref-data.h, sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/binary_op_no64.inc`. Its key integration point is the result-checking macros that compare emitted values against hard-coded hexadecimal expectations. Skip or xfail conditions visible here: none. `dg-final` assertions visible here: none.

## Risks
The main maintenance risk is keeping the hard-coded hexadecimal expectations aligned with the exact intrinsic semantics and supported type matrix as the headers and backend evolve.

## Test/build signals
Primary harness mode: none. Effective-target gates: none. Extra build flags: none. The file contains 0 `dg-final` checks, 0 expected warning directives, and 0 expected error directives. Success is a clean runtime return from `main`/generated helpers with all `CHECK*` comparisons passing.
