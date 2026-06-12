# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-mul.c

## Purpose
This test validates the generic `vec_mul` builtin across several scalar element types by filling arrays, loading them into vectors, multiplying lane-wise, storing the results, and comparing against scalar reference products. It doubles as both a compileability check and a runnable correctness check depending on hardware availability.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_mul`, `vec_vsx_ld`, `vec_vsx_st`.
- Macro/configuration surface: `N=4096`, `define_test_functions=(STYPE, NAMESUFFIX) \`, `execute_test_functions=(STYPE, NAMESUFFIX) \`.

## Control Flow
Macro-generated helpers `init_*`, `vector_tests_*`, and `verify_results_*` allocate one test pipeline per scalar type. `main` simply invokes those pipelines in sequence, letting each one load vector chunks, multiply them, store the result, and compare every element against a scalar reference array.

## Dependencies
- Headers included directly by this file: `altivec.h`.
- Target/compiler options: `/* { dg-options "-mvsx -O3" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Runnable variants use `abort` on the first mismatch, which is precise but gives minimal diagnostics unless the optional debug prints are enabled in the source.

## Test/Build Signals
- `/* { dg-do compile { target { { ! vsx_hw } && powerpc_vsx } } } */`
- `/* { dg-do run { target vsx_hw } } */`
- `/* { dg-options "-mvsx -O3" } */`
