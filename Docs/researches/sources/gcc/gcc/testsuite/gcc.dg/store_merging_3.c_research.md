# Research: sources/gcc/gcc/testsuite/gcc.dg/store_merging_3.c

## Purpose
Compile-only test that a volatile field breaks merge chains and is left as an explicit volatile store. These tests probe the tree store-merging pass across structs, arrays, bitfields, aliasing, endianness, and constant initialization patterns.

## Important APIs/Data Structures
Local helpers/functions under test: `foozero`. Important data structures/types: `bar`. The test also treats dump/assembler patterns as an API boundary for the compiler pass under inspection.

## Control Flow
Execution path: this is compile-only; success is determined by diagnostics and/or dump inspection rather than runtime output. After compilation, `dg-final` directives inspect tree dumps, RTL dumps, assembler, or stack-usage files to confirm the intended transformation occurred or did not occur.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. Target gating matters: /* { dg-require-effective-target non_strict_align } */ The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2 -fdump-tree-store-merging-details" } */

## Integration Points
Primary integration point: the tree store-merging pass and, for some cases, follow-on lowering that materializes wider stores or byte swaps.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Portability risk is explicit because many expectations depend on target features, endianness, pointer size, alignment rules, or backend-specific frame layout.

## Test/Build Signals
Key directives: /* { dg-do compile } */ /* { dg-require-effective-target non_strict_align } */ /* { dg-options "-O2 -fdump-tree-store-merging-details" } */ /* { dg-final { scan-tree-dump "Volatile access terminates all chains" "store-merging" } } */ /* { dg-final { scan-tree-dump-times "=\{v\} 0;" 1 "store-merging" } } */
