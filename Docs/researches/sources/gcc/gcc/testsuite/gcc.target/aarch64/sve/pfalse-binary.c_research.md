# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pfalse-binary.c

## Purpose
This compile-only file checks the optimization behavior of several SVE binary intrinsics when the governing predicate is `svpfalse_b()`. The purpose is to ensure GCC collapses dead-lane operations such as `brkn`, `brkpa`, `brkpb`, and `splice` to the simplest possible return sequence.

## Important APIs/Data Structures
Important APIs are the macro invocations `B(brkn, Zv)`, `B(brkpa, Zv)`, `B(brkpb, Zv)`, and `ALL_DATA(splice, IMPLICITv)` provided by the included macro header. The main data structure is the family of generated wrapper functions created by those macros.

## Control Flow
The file itself has no explicit control flow beyond macro expansion. After preprocessing, each generated function should be a one-instruction or move-only body followed by `ret`, which the final scans count.

## Dependencies
Dependencies are the external macro header `../pfalse-binary_0.h` as included text, ELF target support, unwind-table generation, and the AArch64 SVE optimizer. Includes: ../pfalse-binary_0.h. Directives: { dg-do compile }; { dg-require-effective-target elf }; { dg-options "-O2 -funwind-tables" }; { dg-final { scan-assembler-times {\t.cfi_startproc\n\tpfalse\tp0\.b\n\tret\n} 3 } }; { dg-final { scan-assembler-times {\t.cfi_startproc\n\tmov\tz0\.d, z1\.d\n\tret\n} 12 } }; { dg-final { scan-assembler-times {\t.cfi_startproc\n} 15 } }

## Integration Points
This file integrates macro-generated intrinsic wrappers with the backend simplifier that reasons about an all-false predicate. It is one member of a broader `pfalse-binary*` family that checks different intrinsic classes.

## Risks
Because the file relies on macro expansion counts rather than named functions, any change in macro inventory or emitted helper count will alter the expected totals. The test also assumes that zero-lane semantics remain optimizable to very small bodies.

## Test/Build Signals
Test signals are compile-only assembler-count scans for `.cfi_startproc`, `pfalse p0.b`, and simple `mov z0.d, z1.d` bodies. File directives: { dg-do compile }; { dg-require-effective-target elf }; { dg-options "-O2 -funwind-tables" }; { dg-final { scan-assembler-times {\t.cfi_startproc\n\tpfalse\tp0\.b\n\tret\n} 3 } }; { dg-final { scan-assembler-times {\t.cfi_startproc\n\tmov\tz0\.d, z1\.d\n\tret\n} 12 } }; { dg-final { scan-assembler-times {\t.cfi_startproc\n} 15 } }

