# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/alias-18.c

## Purpose
This file is a GCC testsuite SSA or middle-end optimization regression for `alias-18.c`. DejaGnu treats it as a `compile` testcase, with the contract encoded in inline `dg-*` directives. It focuses on SSA-based simplification, alias reasoning, propagation, or canonicalization, typically by reducing one optimizer bug to a compact reproducer. The visible entrypoints or helper routines are test0, test1, test2, test3, test4, test5, test6, test7, test8. Scenario-shaping compiler options include -O2 -fdump-tree-fre1-details -fdump-tree-optimized.

## Important APIs/data structures
- Functions declared or defined in the file: test0, test1, test2, test3, test4, test5, test6, test7, test8.
- Struct types carrying optimizer-visible layout: A, B.
- File-scope objects or declaration anchors: g.

## Control flow
Execution pressure flows through test0, test1, test2, test3, test4, test5, test6, test7, and 1 more. Visible statement structure includes 13 `return`. Post-compile validation also inspects emitted artifacts with patterns such as with 0, with 1, with 3, with 4, and 6 more.

## Dependencies
Compiler configuration dependencies are selected with -O2 -fdump-tree-fre1-details -fdump-tree-optimized. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2 -fdump-tree-fre1-details -fdump-tree-optimized. `dg-final` appears 10 time(s) to gate the target or validate the final artifact. Artifact checks scan for patterns such as with 0, with 1, with 3, with 4, and 6 more. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/alias-18.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Any scan over tree, IPA, RTL, or assembler dumps is brittle against pass renaming and harmless formatting churn. The main risk is that a compact reduced reproducer stops matching the optimizer phase ordering or canonical form it was written against.

## Test/build signals
Build/test signal summary: 88 source lines, 1461 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 10 `dg-final` marker(s), artifact scan coverage, SSA optimization coverage.
