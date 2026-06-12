# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-ldl-1.c

## Purpose
This runnable test checks the `vec_ldl`/`vec_lvxl` aligned load builtin family across signed, unsigned, integer, and floating vector element types. It focuses on address alignment, offset handling, and overload resolution for both scalar-element pointers and vector pointers.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_ldl`, `vec_lvxl`.
- Top-level entry points: `doInitialization`, `main`.
- Global/static data used by the test: `vector long long int lv;`; `vector unsigned long long int ulv;`; `vector int iv;`; `vector unsigned int uiv;`; `vector short sv;`; `vector unsigned short usv;`.

## Control Flow
`main` initializes representative vectors and expected outputs, then compares computed results with `vec_all_eq` or scalar equality before calling `abort` on failure. Helper entry points in this file include `doInitialization`.

## Dependencies
- Headers included directly by this file: `altivec.h`, `stdlib.h`.
- Effective-target gates: `/* { dg-require-effective-target vsx_hw } */`.
- Target/compiler options: `/* { dg-options "-mvsx -O0 -Wall" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Runnable variants use `abort` on the first mismatch, which is precise but gives minimal diagnostics unless the optional debug prints are enabled in the source.

## Test/Build Signals
- `/* { dg-do run { target powerpc*-*-* } } */`
- `/* { dg-require-effective-target vsx_hw } */`
- `/* { dg-options "-mvsx -O0 -Wall" } */`
