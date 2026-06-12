# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-2.c

## Purpose
Exercises tree-SSA folding, return-value inference, or warning-preserving behavior for `sprintf`/`snprintf` family builtins with known format behavior.

## Important APIs/Data Structures
- Preprocessor scaffolding: `CAT`, `EQL`, `INT_MAX`, `INT_MIN`, `LONG_MAX`, `LONG_MIN`, `RNG`, `concat`.
- Builtins referenced directly: `__builtin_sprintf`.
- Relevant API surface includes: `__builtin_sprintf`.
- The tests commonly encode expectations through helper macros that emit sentinel calls, compare folded lengths, or attach warning directives to individual format strings.

## Control Flow
These files use helper macros to turn inferred `sprintf`/`snprintf` lengths and branch elimination into observable success/failure calls, or to verify which builtin calls may be replaced with cheaper helpers. The test harness is intentionally structured so the optimized dump reveals whether GCC proved exact lengths, lower/upper bounds, or preserved calls that must stay for correctness.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Semantic dependencies include GCC builtin handling for `__builtin_sprintf`.
- Target gating and environment assumptions: { dg-final { scan-tree-dump-times "> \\\[local count: \[0-9INV\]*\\\]:\n *must_not_eliminate" 127 "optimized" { target { ilp32 || lp64 } } } }; { dg-final { scan-tree-dump-times "> \\\[local count: \[0-9INV\]*\\\]:\n *must_not_eliminate" 94 "optimized" { target { ! { ilp32 || lp64 } } } } }.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -fprintf-return-value -fdump-tree-optimized -w" }.

## Integration Points
- Integrates with the GCC testsuite as a compile-only or run-time regression that uses annotated warnings and dump scans to validate middle-end format reasoning.

## Risks
- The central risk is folding a formatted-output call too aggressively, which can lose failure behavior, checked-entry semantics, locale/encoding subtleties, or the exact warning text the testsuite expects.
- Use of `volatile` anchors means minor optimizer reorderings can invalidate the intended observation points if a pass stops respecting those anchors in the same way.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O2 -fprintf-return-value -fdump-tree-optimized -w" }.
- Primary verification signals: { dg-final { scan-tree-dump-times "> \\\[local count: \[0-9INV\]*\\\]:\n *must_not_eliminate" 127 "optimized" { target { ilp32 || lp64 } } } } | { dg-final { scan-tree-dump-times "> \\\[local count: \[0-9INV\]*\\\]:\n *must_not_eliminate" 94 "optimized" { target { ! { ilp32 || lp64 } } } } } | { dg-final { scan-tree-dump-not ";\n *must_not_eliminate" "optimized" } }.
