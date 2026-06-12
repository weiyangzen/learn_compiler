# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-srad-modulo.c

## Purpose
This runnable regression test checks that a shift-count vector created with `vec_splat_s8` can safely drive `vec_vsrad` after gimple folding, relying on the instruction using only the low 6 bits of each control lane.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_sradi`, `vec_splat_s8`, `vec_vsrad`, `__builtin_abort`.
- Top-level entry points: `vec_sradi`, `__attribute__`, `main`.
- Local typedefs and vector aliases: `typedef __vector unsigned long long vui64_t;`; `typedef __vector long long vi64_t;`.
- Global/static data used by the test: `typedef __vector unsigned long long vui64_t;`; `typedef __vector long long vi64_t;`.

## Control Flow
`main` initializes representative vectors and expected outputs, then compares computed results with `vec_all_eq` or scalar equality before calling `abort` on failure. Helper entry points in this file include `vec_sradi`, `__attribute__`.

## Dependencies
- Headers included directly by this file: `altivec.h`.
- Target/compiler options: `/* { dg-options "-O2 -mvsx" } */` `/* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Runnable variants use `abort` on the first mismatch, which is precise but gives minimal diagnostics unless the optional debug prints are enabled in the source. These regression tests intentionally rely on only the low 6 bits of the shift-count vector being used; any front-end or optimizer change that assumes the casted control vector has stronger type semantics could reintroduce the bug.

## Test/Build Signals
- `/* { dg-do run { target { p8vector_hw } } } */`
- `/* { dg-options "-O2 -mvsx" } */`
- `/* { dg-additional-options "-mdejagnu-cpu=power8" { target { ! has_arch_pwr8 } } } */`
