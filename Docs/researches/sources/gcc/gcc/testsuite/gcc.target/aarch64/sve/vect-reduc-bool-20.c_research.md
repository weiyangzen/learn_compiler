# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/vect-reduc-bool-20.c

Observed source facts: functions/macros include `vec_slp_cmp, vec_slp_cmp1` and `no macros`. Target/build context: dg-do compile ; dg-additional-options "-mautovec-preference=sve-only -fdump-tree-vect-details -O3 --param vect-epilogues-nomask=0" .

## Purpose
This file checks vectorization of scalar boolean state updates that form an SLP-friendly bundle of comparison accumulators. `vect-reduc-bool-20.c` uses `element array` storage for `p` unless the source reshapes the problem around pointer arguments.

## Important APIs/Data Structures
The main data structure is the input array `p` or the pointer-driven buffers in the SLP case. The file relies on `bool` accumulators (`r`, `x0`..`x3`) and uses `noipa` on reduction kernels so the vectorizer sees them directly. The dejagnu directives also request vector dumps or exact assembly body checks.

## Control Flow
Most variants initialize a boolean accumulator, iterate over the active element range, and fold `(value != 0)` into the accumulator with `&=`, `|=`, or `^=`. Run tests then populate arrays and check the returned boolean across many lengths; compile-only tests instead look for the expected predicate operations, population-count logic, or vectorization dump markers.

## Dependencies
The file depends on the GCC vectorizer, AArch64 SVE support, and in some cases `<stdbool.h>` or `<stdint.h>`. There are no cross-project dependencies beyond the dejagnu harness and target-effective checks.

## Integration Points
These tests sit at the boundary between GIMPLE vector reduction formation and AArch64 lowering. They validate that scalar boolean folds become predicate compares, `any`/`none` reductions, or count-and-parity sequences, and they also stress epilogue handling when `vect-epilogues-nomask=0` is enabled.

## Risks
Boolean reductions are brittle because they combine scalar truth semantics with vector masks and short logical types. Regressions can come from widened comparisons, incorrect initial accumulator values, parity miscompilation for xor reductions, or masked-epilogue formation that changes final truth values. Compile-only files also risk false positives if assembly regexes still match after a semantic regression elsewhere.

## Test/Build Signals
- `dg-do compile `
