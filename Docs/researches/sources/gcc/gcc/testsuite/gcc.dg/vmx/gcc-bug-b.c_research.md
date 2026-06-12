# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/gcc-bug-b.c

## Purpose
- Collects a diverse group of VMX intrinsics in one function to stress register allocation and builtin lowering across arithmetic, conversion, splat, permutation-like, and control intrinsics.
- The file is effectively a compact intrinsic smoke test under compile-only conditions.

## Important APIs and Data Structures
- Global vectors span byte, short, int, and float types.
- The intrinsic set includes `vec_add`, `vec_ceil`, `vec_vcfux`, `vec_splat_s16`, `vec_vsldoi`, `vec_vmaddfp`, `vec_dss`, `vec_dssall`, `vec_mtvscr`, and `vec_mfvscr`.

## Control Flow
- `test()` is a straight-line sequence of intrinsic calls that assign into global vector temporaries or issue side-effecting control operations.
- There is no branching, making the regression specifically about whether all these builtin forms can coexist in one compilation unit.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- This file integrates with the AltiVec header overloads and the backend support for a broad slice of VMX builtins.
- It is closely related to `ira2.c`, which uses nearly the same intrinsic mix to exercise register allocation.

## Risks
- Without runtime validation, the source cannot detect semantic miscompilation of the intrinsic results.
- Control instructions like `vec_dss` and VSCR access are especially hard to validate in a compile-only test.

## Test and Build Signals
- This source is structured as a compile-side regression: there is no in-file runtime oracle, so acceptance or expected diagnostics are the main signal.
- The explicit compile-only directive means builtin acceptance and lowering are the expected outputs.
- GCC testsuite directives mark this translation unit as a compile-only regression.
