# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/ira2.c

## Purpose
- Collects a mixed intrinsic workload to stress GCC's integrated register allocator on VMX code.
- The file is compile-only and intentionally broad rather than semantically verified.

## Important APIs and Data Structures
- Global vectors span byte, short, int, and float types, mirroring the more general intrinsic smoke test `gcc-bug-b.c`.
- The intrinsic set includes arithmetic, conversion, control, and VSCR operations such as `vec_add`, `vec_ceil`, `vec_vcfux`, `vec_vsldoi`, `vec_vmaddfp`, `vec_dss`, `vec_dssall`, `vec_mtvscr`, and `vec_mfvscr`.

## Control Flow
- `test()` executes the intrinsic sequence in a straight line, assigning results back into global vector temporaries.
- The commented-out `vec_dstst` line documents an additional form that was intentionally excluded from this exact stress mix.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- This source integrates with the VMX builtin set and the backend's ability to keep many unrelated vector values live across a single function body.
- It is closely related to `gcc-bug-b.c`, but its filename and context make the register allocator angle explicit.

## Risks
- No runtime oracle checks the computed values or side effects.
- Because the source is compile-only, it mainly guards against allocator failures, ICEs, or obviously invalid lowering.

## Test and Build Signals
- This source is structured as a compile-side regression: there is no in-file runtime oracle, so acceptance or expected diagnostics are the main signal.
- The `dg-do compile` directive confirms the file is aimed at allocator and builtin acceptance behavior.
- GCC testsuite directives mark this translation unit as a compile-only regression.
