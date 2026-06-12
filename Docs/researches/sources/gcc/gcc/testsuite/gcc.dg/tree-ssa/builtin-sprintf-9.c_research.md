# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-9.c

PR context: `tree-optimization/86274`.

## Purpose
Exercises tree-SSA folding, return-value inference, or warning-preserving behavior for `sprintf`/`snprintf` family builtins with known format behavior.

## Important APIs/Data Structures
- Preprocessor scaffolding: `CAT`, `CONCAT`, `ELIM`, `FAIL`, `FAILNAME`, `KEEP`, `WARN`, `sink`.
- Builtins referenced directly: `__builtin_nan`.
- Relevant API surface includes: `snprintf`, `sprintf`, `test_warn_sprintf_f`.
- The tests commonly encode expectations through helper macros that emit sentinel calls, compare folded lengths, or attach warning directives to individual format strings.

## Control Flow
These files use helper macros to turn inferred `sprintf`/`snprintf` lengths and branch elimination into observable success/failure calls, or to verify which builtin calls may be replaced with cheaper helpers. The test harness is intentionally structured so the optimized dump reveals whether GCC proved exact lengths, lower/upper bounds, or preserved calls that must stay for correctness.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Semantic dependencies include GCC builtin handling for `__builtin_nan`.
- Target gating and environment assumptions: { dg-require-effective-target double64 }; { dg-skip-if "not IEEE float layout" { "pdp11-*-*" } }.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -Wall -fdump-tree-optimized" }.

## Integration Points
- Integrates with the GCC testsuite as a compile-only or run-time regression that uses annotated warnings and dump scans to validate middle-end format reasoning.
- Warning annotations are part of the integration contract: line-local `dg-warning`, `dg-message`, or `dg-bogus` directives encode the expected user-facing diagnostics alongside optimization behavior.

## Risks
- The central risk is folding a formatted-output call too aggressively, which can lose failure behavior, checked-entry semantics, locale/encoding subtleties, or the exact warning text the testsuite expects.
- Target gating matters: removing or changing the effective-target assumptions could turn a valid middle-end regression into a spurious portability failure.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-require-effective-target double64 } | { dg-skip-if "not IEEE float layout" { "pdp11-*-*" } } | { dg-options "-O2 -Wall -fdump-tree-optimized" }.
- Primary verification signals: { dg-final { scan-tree-dump-times "call_in_true_branch_not_eliminated_" 0 "optimized" } } | { dg-final { scan-tree-dump-times "call_made_in_true_branch_" 6 "optimized" } } | { dg-final { scan-tree-dump-times "call_made_in_false_branch_" 6 "optimized" } }.
- Build-time signal also includes the inline diagnostic annotations attached to individual test calls or expressions.
