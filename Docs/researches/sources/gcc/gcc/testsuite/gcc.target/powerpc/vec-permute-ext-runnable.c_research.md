# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-permute-ext-runnable.c

## Purpose
This runnable Power10 test exercises `vec_permx`, an extended vector permute builtin, across signed, unsigned, integer, floating, and doubleword vector types. The masks are chosen so each result lane visibly proves which source vector and which byte slice was selected.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_permx`, `vec_all_eq`.
- Top-level entry points: `main`.
- Macro/configuration surface: `DEBUG=0`.
- Global/static data used by the test: `vector signed char vsrc_a_char, vsrc_b_char;`; `vector signed char vresult_char;`; `vector signed char expected_vresult_char;`; `vector unsigned char vsrc_a_uchar, vsrc_b_uchar, vsrc_c_uchar;`; `vector unsigned char vresult_uchar;`; `vector unsigned char expected_vresult_uchar;`.

## Control Flow
`main` initializes representative vectors and expected outputs, then compares computed results with `vec_all_eq` or scalar equality before calling `abort` on failure. Helper entry points in this file include no standalone helpers.

## Dependencies
- Headers included directly by this file: `altivec.h`, `stdio.h`.
- Effective-target gates: `/* { dg-require-effective-target power10_ok } */`.
- Target/compiler options: `/* { dg-options "-mdejagnu-cpu=power10 -save-temps" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Runnable variants use `abort` on the first mismatch, which is precise but gives minimal diagnostics unless the optional debug prints are enabled in the source.

## Test/Build Signals
- `/* { dg-do run { target { power10_hw } } } */`
- `/* { dg-do link { target { ! power10_hw } } } */`
- `/* { dg-require-effective-target power10_ok } */`
- `/* { dg-options "-mdejagnu-cpu=power10 -save-temps" } */`
- `/* { dg-final { scan-assembler-times {\mxxpermx\M} 10 } } */`
