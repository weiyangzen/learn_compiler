# Research: sources/gcc/gcc/testsuite/gcc.dg/store_merging_5.c

## Purpose
Compile-only test that unrelated nonconstant stores do not prevent merging a constant zeroing chain. These tests probe the tree store-merging pass across structs, arrays, bitfields, aliasing, endianness, and constant initialization patterns.

## Important APIs/Data Structures
Local helpers/functions under test: `foo1`. Important data structures/types: `bar`. The test also treats dump/assembler patterns as an API boundary for the compiler pass under inspection.

## Control Flow
Execution path: this is compile-only; success is determined by diagnostics and/or dump inspection rather than runtime output. After compilation, `dg-final` directives inspect tree dumps, RTL dumps, assembler, or stack-usage files to confirm the intended transformation occurred or did not occur.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. Target gating matters: /* { dg-require-effective-target store_merge } */ { dg-final { scan-tree-dump-times "MEM\\\[.*\\\]" 1 "store-merging" { target { ! store_merge } } } } { dg-final { scan-tree-dump-times "MEM <unsigned int> \\\[.*\\\]" 1 "store-merging" { target { store_merge && ilp32 } } } } The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2 -fno-tree-vectorize -fdump-tree-store-merging" } */

## Integration Points
Primary integration point: the tree store-merging pass and, for some cases, follow-on lowering that materializes wider stores or byte swaps.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Portability risk is explicit because many expectations depend on target features, endianness, pointer size, alignment rules, or backend-specific frame layout.

## Test/Build Signals
Key directives: /* { dg-do compile } */ /* { dg-require-effective-target store_merge } */ /* { dg-options "-O2 -fno-tree-vectorize -fdump-tree-store-merging" } */ /* { dg-final { scan-tree-dump-times "Merging successful" 1 "store-merging" } } { dg-final { scan-tree-dump-times "MEM\\\[.*\\\]" 1 "store-merging" { target { ! store_merge } } } } { dg-final { scan-tree-dump-times "MEM <unsigned int> \\\[.*\\\]" 1 "store-merging" { target { store_merge && ilp32 } } } }
