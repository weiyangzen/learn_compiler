# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pfalse-binary_opt_single_n.c

## Purpose
This compile-only file covers the `max`, `min`, `maxnm`, and `minnm` intrinsic families under an all-false predicate. The purpose is to ensure GCC simplifies these binary operations the same way it simplifies the rest of the `pfalse` matrix, even for operations with NaN-sensitive floating variants.

## Important APIs/Data Structures
Important APIs are the macro expansions `ALL_ARITH(max, MXZ)`, `ALL_ARITH(min, MXZ)`, `ALL_FLOAT(maxnm, MXZ)`, and `ALL_FLOAT(minnm, MXZ)` from `../pfalse-binary_0.h`. The generated wrapper family is the core data structure under test.

## Control Flow
The source itself is declarative. Macro-generated functions should collapse to tiny optimized stubs, and the final scans count how many bodies become plain returns versus zero-materializing sequences.

## Dependencies
Dependencies are the macro header `../pfalse-binary_0.h`, ELF support, unwind tables, and the optimizer’s false-predicate reasoning for arithmetic and NaN-aware floating operations. Includes: ../pfalse-binary_0.h. Directives: { dg-do compile }; { dg-require-effective-target elf }; { dg-options "-O2 -funwind-tables" }; { dg-final { scan-assembler-times {\t.cfi_startproc\n\tret\n} 56 } }; { dg-final { scan-assembler-times {\t.cfi_startproc\n\tmovi?\t[vdz]([0-9]+)\.?(?:[0-9]*[bhsd])?, #?0\n\tret\n} 112 } }; { dg-final { scan-assembler-times {\t.cfi_startproc\n} 168 } }

## Integration Points
This file integrates intrinsic expansion and dead-lane optimization for an operation family that is sometimes special-cased for floating semantics. It complements the broader matrix in `pfalse-binary_opt_n.c`.

## Risks
As with the other count-based macro tests, changes in helper macro inventory or body-canonicalization strategy can invalidate the totals. The file is good at catching missing simplification but not at localizing the exact culprit without further inspection.

## Test/Build Signals
Test signals are compile-only assembler-count scans expecting 168 total functions with defined counts for pure `ret` and zero-materializing bodies. File directives: { dg-do compile }; { dg-require-effective-target elf }; { dg-options "-O2 -funwind-tables" }; { dg-final { scan-assembler-times {\t.cfi_startproc\n\tret\n} 56 } }; { dg-final { scan-assembler-times {\t.cfi_startproc\n\tmovi?\t[vdz]([0-9]+)\.?(?:[0-9]*[bhsd])?, #?0\n\tret\n} 112 } }; { dg-final { scan-assembler-times {\t.cfi_startproc\n} 168 } }

