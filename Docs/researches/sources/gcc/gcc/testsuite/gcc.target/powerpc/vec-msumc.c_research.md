# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-msumc.c

## Purpose
This runnable Power10 test validates `vec_msumc`, which performs a vector multiply-sum with carry into a `vector unsigned __int128` accumulator. The chosen inputs deliberately wrap from all-ones to one, making carry propagation the central property under test.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_msumc`.
- Top-level entry points: `main`.
- Macro/configuration surface: `DEBUG=0`.
- Global/static data used by the test: `vector unsigned long long arg1, arg2;`; `vector unsigned __int128 arg3, result, expected;`.

## Control Flow
`main` initializes representative vectors and expected outputs, then compares computed results with `vec_all_eq` or scalar equality before calling `abort` on failure. Helper entry points in this file include no standalone helpers.

## Dependencies
- Headers included directly by this file: `altivec.h`, `stdio.h`.
- Effective-target gates: `/* { dg-require-effective-target power10_ok } */`.
- Target/compiler options: `/* { dg-options "-mdejagnu-cpu=power10 -O2" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Runnable variants use `abort` on the first mismatch, which is precise but gives minimal diagnostics unless the optional debug prints are enabled in the source.

## Test/Build Signals
- `/* { dg-do run { target { power10_hw } } } */`
- `/* { dg-require-effective-target power10_ok } */`
- `/* { dg-options "-mdejagnu-cpu=power10 -O2" } */`
