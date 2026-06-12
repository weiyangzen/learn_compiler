# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-init-4.c

## Purpose
This file tests vector initialization and splat construction, either by executing constructors at runtime and checking extracted elements or by compiling small constructor helpers to pin down the exact PowerPC code shape used to build vectors from scalars.

## Important APIs/Data Structures
- Builtins/intrinsics: `vec_extract`.
- Top-level entry points: `check`, `check_splat`, `pack_reg`, `pack_from_ptr`, `pack_const`, `pack_ptr`, `pack_static`, `pack_global`, `splat_reg`, `splat_from_ptr`, `splat_const`, `splat_ptr`, `splat_static`, `splat_global`.
- Macro/configuration surface: `ELEMENTS=-1, 2, 0, -32768, 32767, 53, 1, 16000`, `SPLAT=0x0123`.
- Global/static data used by the test: `vector short sv_global, sp_global;`; `static vector short sv_static, sp_static;`; `static short splat_expected = SPLAT;`; `vector short sv2, sv3;`.

## Control Flow
The compile-only variants are intentionally tiny. A single helper such as `merge`, `splat`, `testu`, or `tests` constructs a vector from scalar arguments so the backend can be checked for a very specific instruction sequence.

## Dependencies
- Headers included directly by this file: `stdlib.h`, `stddef.h`, `altivec.h`.
- Effective-target gates: `/* { dg-require-effective-target vsx_hw } */`.
- Target/compiler options: `/* { dg-options "-O2 -mvsx" } */`.

## Integration Points
It integrates directly with the PowerPC Altivec/VSX builtin surface declared by `altivec.h`. The DejaGNU directives embedded in comments are part of the integration contract: GCC must compile or run the file under the requested CPU/feature set, and the testsuite harness interprets the final scan directives as pass/fail conditions.

## Risks
The test is tightly coupled to a particular ISA level or VSX/Altivec feature gate, so running it on the wrong effective target will either skip it or produce misleading failures. Runnable variants use `abort` on the first mismatch, which is precise but gives minimal diagnostics unless the optional debug prints are enabled in the source.

## Test/Build Signals
- `/* { dg-do run } */`
- `/* { dg-require-effective-target vsx_hw } */`
- `/* { dg-options "-O2 -mvsx" } */`
