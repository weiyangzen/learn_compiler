# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-replace-word-runnable_2.c

## Purpose
This Power10 test checks replacement builtins that update aligned or unaligned vector subfields. The larger runnable file validates `vec_replace_elt` and `vec_replace_unaligned` across multiple element widths, while the smaller file isolates the constant-sized doubleword replacement case that should compile to `vinsd`.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_replace_unaligned`, `vec_all_eq`.
- Top-level entry points: `main`.
- Macro/configuration surface: `DEBUG=0`.
- Global/static data used by the test: `vector unsigned long long int vresult_ullint;`; `vector unsigned long long int expected_vresult_ullint;`; `vector unsigned long long int src_va_ullint;`.

## Control Flow
`main` isolates the constant-size unaligned replacement case by casting an unsigned-long-long vector through `vector unsigned char`, calling `vec_replace_unaligned`, and comparing the resulting doubleword vector against the expected `vinsd`-friendly layout.

## Dependencies
- Headers included directly by this file: `altivec.h`, `stdio.h`.
- Target/compiler options: `/* { dg-options "-mdejagnu-cpu=power10 -save-temps" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Runnable variants use `abort` on the first mismatch, which is precise but gives minimal diagnostics unless the optional debug prints are enabled in the source.

## Test/Build Signals
- `/* { dg-do run { target { power10_hw } } } */`
- `/* { dg-options "-mdejagnu-cpu=power10 -save-temps" } */`
- `/* { dg-final { scan-assembler-times {\mvinsd\M} 1 } } */`
