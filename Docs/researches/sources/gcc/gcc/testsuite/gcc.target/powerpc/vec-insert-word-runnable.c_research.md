# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-insert-word-runnable.c

## Purpose
This runnable Power10 test validates `vec_insertl` for byte, halfword, word, and doubleword insertions, covering both scalar-source and vector-source forms with low-index semantics.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_insertl`, `vec_all_eq`, `vec_inserth`.
- Top-level entry points: `main`.
- Macro/configuration surface: `DEBUG=0`.
- Global/static data used by the test: `vector unsigned char vresult_ch;`; `vector unsigned char expected_vresult_ch;`; `vector unsigned char src_va_ch;`; `vector unsigned char src_vb_ch;`; `vector unsigned short vresult_sh;`; `vector unsigned short expected_vresult_sh;`.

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
- `/* { dg-final { scan-assembler {\mvinsblx\M} } } */`
- `/* { dg-final { scan-assembler {\mvinshlx\M} } } */`
- `/* { dg-final { scan-assembler {\mvinswlx\M} } } */`
- `/* { dg-final { scan-assembler {\mvinsdlx\M} } } */`
- `/* { dg-final { scan-assembler {\mvinsbvlx\M} } } */`
- `/* { dg-final { scan-assembler {\mvinshvlx\M} } } */`
- `/* { dg-final { scan-assembler {\mvinswvlx\M} } } */`
- `/* { dg-final { scan-assembler {\mvinsbrx\M} } } */`
- `/* { dg-final { scan-assembler {\mvinshrx\M} } } */`
- `/* { dg-final { scan-assembler {\mvinswrx\M} } } */`
- `/* { dg-final { scan-assembler {\mvinsdrx\M} } } */`
- `/* { dg-final { scan-assembler {\mvinsbvrx\M} } } */`
- `/* { dg-final { scan-assembler {\mvinshvrx\M} } } */`
- `/* { dg-final { scan-assembler {\mvinswvrx\M} } } */`
