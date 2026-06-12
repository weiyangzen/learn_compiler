# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/zip1_1.c

Observed source facts: functions/macros include `T, PERMUTE` and `BIAS, MASK_2, MASK_4, MASK_8, MASK_16, MASK_32, INDEX_4, INDEX_8`. Target/build context: dg-do compile ; dg-options "-O -msve-vector-bits=256" .

## Purpose
This file verifies that `__builtin_shuffle` patterns representing interleaving lower or upper halves are recognized as SVE `zip1` operations rather than being expanded through generic table lookups.

## Important APIs/Data Structures
The tests define fixed-size GNU vector types, permutation-building macros (`MASK_*` or `PERM*`), and functions that return the shuffled vector. The larger `_2` variants also embed expected function bodies for many element sizes and one- vs two-input shuffles.

## Control Flow
There is no dynamic control flow beyond returning the result of `__builtin_shuffle`. The functional content lies in how the shuffle mask is constructed: `zip1_1.c` and `zip2_1.c` vary `BIAS` to choose lower or upper interleaves, while the larger assembly tests enumerate many concrete functions and check the exact load/zip/store sequence.

## Dependencies
The files depend on GNU vector extensions, `_Float16`/`__bf16` support in the larger cases, AArch64 SVE code generation, and dejagnu assembly scanners. `zip2_1.c` also depends directly on `zip1_1.c` through textual inclusion.

## Integration Points
These tests exercise the middle-end shuffle canonicalizer and the AArch64 backend matcher that maps lane interleaves onto `zip1` or `zip2`. The explicit `scan-assembler-not` guard against `tbl` catches fallback code generation that would indicate missed pattern recognition.

## Risks
Shuffle lowering is sensitive to endian assumptions, vector-width modeling, and exact mask construction. Backend changes can accidentally preserve semantics while emitting a slower generic permutation sequence, or can mis-handle two-input interleaves for wider aggregate types.

## Test/Build Signals
- `dg-do compile `
