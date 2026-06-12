# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pfalse-binary_opt_n.c

## Purpose
This compile-only file is the large optimization matrix for binary SVE intrinsics under an all-false predicate. It verifies that broad families of arithmetic, logical, and floating-point operations simplify to either plain returns, zero-vector materialization, or trivial predicate results instead of performing useless work.

## Important APIs/Data Structures
Important APIs are the macro families `ALL_ARITH`, `ALL_INTEGER`, `ALL_FLOAT_AND_SD_INTEGER`, `ALL_FLOAT`, and the `B(..., Zv)` predicate forms, all expanded from `../pfalse-binary_0.h`. The important data structure is the large generated set of wrappers covering many element types and operation modes.

## Control Flow
The file has no handwritten runtime control flow. Its effective logic is the macro-generated function inventory, and the final DejaGNU scans validate the aggregate counts of optimized body shapes.

## Dependencies
Dependencies are the external macro header `../pfalse-binary_0.h`, ELF and unwind-table support, and the AArch64 SVE optimizer’s dead-lane simplification rules. Includes: ../pfalse-binary_0.h. Directives: { dg-do compile }; { dg-require-effective-target elf }; { dg-options "-O2 -funwind-tables" }; { dg-final { scan-assembler-times {\t.cfi_startproc\n\tret\n} 224 } }; { dg-final { scan-assembler-times {\t.cfi_startproc\n\tmovi?\t[vdz]([0-9]+)\.?(?:[0-9]*[bhsd])?, #?0\n\tret\n} 448 } }; { dg-final { scan-assembler-times {\t.cfi_startproc\n\tpfalse\tp0\.b\n\tret\n} 7 } }; { dg-final { scan-assembler-times {\t.cfi_startproc\n} 679 } }

## Integration Points
This file integrates front-end intrinsic wrappers with backend simplification across a very wide operation set. It is the central stress test in the `pfalse-binary*` family.

## Risks
The breadth of macro expansion makes the file excellent at detecting systemic regressions but poor at pinpointing them from the count alone. Any addition or removal of generated variants in the helper macro header also requires count maintenance here.

## Test/Build Signals
Test signals are compile-only assembler-count scans expecting 679 total functions and specific totals for plain `ret`, zero-materialization, and `pfalse` predicate bodies. File directives: { dg-do compile }; { dg-require-effective-target elf }; { dg-options "-O2 -funwind-tables" }; { dg-final { scan-assembler-times {\t.cfi_startproc\n\tret\n} 224 } }; { dg-final { scan-assembler-times {\t.cfi_startproc\n\tmovi?\t[vdz]([0-9]+)\.?(?:[0-9]*[bhsd])?, #?0\n\tret\n} 448 } }; { dg-final { scan-assembler-times {\t.cfi_startproc\n\tpfalse\tp0\.b\n\tret\n} 7 } }; { dg-final { scan-assembler-times {\t.cfi_startproc\n} 679 } }

