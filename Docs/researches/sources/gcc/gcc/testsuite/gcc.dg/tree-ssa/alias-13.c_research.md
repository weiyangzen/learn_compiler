# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/alias-13.c

## Purpose
This file is a GCC testsuite SSA or middle-end optimization regression for `alias-13.c`. DejaGnu treats it as a `link` testcase, with the contract encoded in inline `dg-*` directives. It focuses on SSA-based simplification, alias reasoning, propagation, or canonicalization, typically by reducing one optimizer bug to a compact reproducer. The visible entrypoints or helper routines are link_failure, g, t, main. Scenario-shaping compiler options include -O2.

## Important APIs/data structures
- Functions declared or defined in the file: link_failure, g, t, main.
- Struct types carrying optimizer-visible layout: a.
- File-scope objects or declaration anchors: aa.

## Control flow
Execution pressure flows through link_failure, g, t, main. Visible statement structure includes 1 `if`, 1 `return`. `main` serves as the harness entrypoint that seeds inputs, invokes the reduced reproducer, and leaves result checking to direct comparisons or dump expectations.

## Dependencies
Compiler configuration dependencies are selected with -O2. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-do` contributes link. `dg-options` contributes -O2. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/alias-13.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
The main risk is that a compact reduced reproducer stops matching the optimizer phase ordering or canonical form it was written against.

## Test/build signals
Build/test signal summary: 34 source lines, 311 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), SSA optimization coverage.
