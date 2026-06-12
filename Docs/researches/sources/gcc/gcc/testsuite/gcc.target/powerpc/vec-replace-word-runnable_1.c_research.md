# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-replace-word-runnable_1.c

## Purpose
This Power10 test checks replacement builtins that update aligned or unaligned vector subfields. The larger runnable file validates `vec_replace_elt` and `vec_replace_unaligned` across multiple element widths, while the smaller file isolates the constant-sized doubleword replacement case that should compile to `vinsd`.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_replace_elt`, `vec_all_eq`, `vec_replace_unaligned`.
- Top-level entry points: `main`.
- Macro/configuration surface: `DEBUG=0`.
- Global/static data used by the test: `vector unsigned char src_va_uchar;`; `vector unsigned char expected_vresult_uchar;`; `vector unsigned int vresult_uint;`; `vector unsigned int expected_vresult_uint;`; `vector unsigned int src_va_uint;`; `vector unsigned int src_vb_uint;`.

## Control Flow
`main` walks through aligned and unaligned replacement scenarios for multiple element sizes. Each block initializes source vectors and expected vectors, invokes `vec_replace_elt` or `vec_replace_unaligned`, and then aborts if any lane differs from expectation.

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
- `/* { dg-final { scan-assembler-times {\mvinsw\M} 6 } } */`
- `/* { dg-final { scan-assembler-times {\mvinsd\M} 6 } } */`
