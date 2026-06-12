# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-splati-runnable.c

## Purpose
This runnable Power10 test validates immediate splat builtins such as `vec_splati`, `vec_splatid`, and `vec_splati_ins`. It covers integer, float, and double immediates, including one intentionally undefined subnormal case that exists only to force instruction emission.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_splati`, `vec_all_eq`, `vec_splatid`, `vec_splati_ins`.
- Top-level entry points: `main`.
- Macro/configuration surface: `DEBUG=0`.
- Global/static data used by the test: `volatile vector double vresult_d_undefined;`; `vector int vsrc_a_int;`; `vector int vresult_int;`; `vector int expected_vresult_int;`; `vector unsigned int vsrc_a_uint;`; `vector unsigned int vresult_uint;`.

## Control Flow
`main` initializes representative vectors and expected outputs, then compares computed results with `vec_all_eq` or scalar equality before calling `abort` on failure. Helper entry points in this file include no standalone helpers.

## Dependencies
- Headers included directly by this file: `altivec.h`, `stdio.h`.
- Effective-target gates: `/* { dg-require-effective-target power10_ok } */`.
- Target/compiler options: `/* { dg-options "-mdejagnu-cpu=power10 -save-temps -O2" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions. At a backend level, the file is tied to instruction selection in the PowerPC port, so mnemonic changes or different combine decisions can change the expected assembly without any source-level API changes.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Runnable variants use `abort` on the first mismatch, which is precise but gives minimal diagnostics unless the optional debug prints are enabled in the source. One case intentionally feeds a subnormal immediate to `vec_splatid` and documents the result as undefined, so the test can only assert code generation, not numerical output, for that case.

## Test/Build Signals
- `/* { dg-do run { target { power10_hw } } } */`
- `/* { dg-do link { target { ! power10_hw } } } */`
- `/* { dg-require-effective-target power10_ok } */`
- `/* { dg-options "-mdejagnu-cpu=power10 -save-temps -O2" } */`
- `/* { dg-final { scan-assembler-times {\mxxspltiw\M} 3 } } */`
- `/* { dg-final { scan-assembler-times {\mxxspltidp\M} 3 } } */`
- `/* { dg-final { scan-assembler-times {\mxxsplti32dx\M} 3 } } */`
