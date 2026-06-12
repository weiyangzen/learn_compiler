# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-shift-double-runnable-int128.c

## Purpose
This runnable Power10 test exercises the 128-bit vector shift builtins on `vector signed __int128` and `vector unsigned __int128`, covering doubleword shifts, byte shifts, and variable shift-count forms that take signed or unsigned byte vectors as control inputs.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_all_eq`, `vec_srdb`, `vec_sldb`, `vec_sld`, `vec_sll`, `vec_srl`, `vec_slo`, `vec_sro`, `vec_sldw`.
- Top-level entry points: `main`.
- Macro/configuration surface: `DEBUG=0`, `ACTION_2ARG_UNSIGNED=(NAME, TYPE_NAME)				\`, `ACTION_2ARG_SIGNED=(NAME, TYPE_NAME)				\`, `ACTION_3ARG=(NAME, TYPE_NAME, CONST)				\`, `ACTION_2ARG_UNSIGNED=(NAME, TYPE_NAME)	\`, `ACTION_2ARG_SIGNED=(NAME, TYPE_NAME)	\`, `ACTION_2ARG=(NAME, TYPE_NAME)		\`, `ACTION_3ARG=(NAME, TYPE_NAME, CONST)	\`.
- Global/static data used by the test: `vector signed __int128 vresult_s128;`; `vector signed __int128 expected_vresult_s128;`; `vector signed __int128 src_va_s128;`; `vector signed __int128 src_vb_s128;`; `vector unsigned __int128 vresult_u128;`; `vector unsigned __int128 expected_vresult_u128;`.

## Control Flow
`main` initializes representative vectors and expected outputs, then compares computed results with `vec_all_eq` or scalar equality before calling `abort` on failure. Helper entry points in this file include no standalone helpers.

## Dependencies
- Headers included directly by this file: `altivec.h`, `stdio.h`.
- Effective-target gates: `/* { dg-require-effective-target int128 } */`.
- Target/compiler options: `/* { dg-options "-mdejagnu-cpu=power10 -save-temps" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Runnable variants use `abort` on the first mismatch, which is precise but gives minimal diagnostics unless the optional debug prints are enabled in the source.

## Test/Build Signals
- `/* { dg-do run  { target power10_hw } } */`
- `/* { dg-do compile  { target { ! power10_hw } } } */`
- `/* { dg-require-effective-target int128 } */`
- `/* Need -save-temps for dg-final scan-assembler-times at end of test.  */`
- `/* { dg-options "-mdejagnu-cpu=power10 -save-temps" } */`
- `/* { dg-final { scan-assembler-times {\mvsrdbi\M} 2 } } */`
- `/* { dg-final { scan-assembler-times {\mvsldbi\M} 2 } } */`
- `/* { dg-final { scan-assembler-times {\mvsl\M} 2 } } */`
- `/* { dg-final { scan-assembler-times {\mvsr\M} 2 } } */`
- `/* { dg-final { scan-assembler-times {\mvslo\M} 4 } } */`
- `/* { dg-final { scan-assembler-times {\mvsro\M} 4 } } */`
