# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/alias-35.c

## Purpose
This file is a GCC testsuite SSA or middle-end optimization regression for `alias-35.c`. DejaGnu treats it as a `compile` testcase, with the contract encoded in inline `dg-*` directives. Top-of-file notes describe intent such as PR70128. It focuses on SSA-based simplification, alias reasoning, propagation, or canonicalization, typically by reducing one optimizer bug to a compact reproducer. The visible entrypoints or helper routines are foo. Scenario-shaping compiler options include -O2 -fno-strict-aliasing -fdump-tree-optimized.

## Important APIs/data structures
- Functions declared or defined in the file: foo.
- `extern` contracts relied on from the harness, libc, or companion translation units: bar, baz.

## Control flow
Execution pressure flows through foo. Visible statement structure includes 1 `if`. Post-compile validation also inspects emitted artifacts with patterns such as = 1;.

## Dependencies
The file expects companion definitions from the harness, runtime, or libc for bar, baz. Compiler configuration dependencies are selected with -O2 -fno-strict-aliasing -fdump-tree-optimized. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2 -fno-strict-aliasing -fdump-tree-optimized. `dg-final` appears 1 time(s) to gate the target or validate the final artifact. Artifact checks scan for patterns such as = 1;. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/alias-35.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Any scan over tree, IPA, RTL, or assembler dumps is brittle against pass renaming and harmless formatting churn. The main risk is that a compact reduced reproducer stops matching the optimizer phase ordering or canonical form it was written against.

## Test/build signals
Build/test signal summary: 18 source lines, 371 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), artifact scan coverage, SSA optimization coverage.
