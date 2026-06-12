# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-sprintf-6.c

PR context: `middle-end/78476`, `middle-end/78512`, `middle-end/78512`.

## Purpose
Exercises tree-SSA folding, return-value inference, or warning-preserving behavior for `sprintf`/`snprintf` family builtins with known format behavior.

## Important APIs/Data Structures
- Preprocessor scaffolding: `CAT`, `CONCAT`, `R`, `T`.
- Builtins referenced directly: `__builtin_snprintf`.
- Relevant API surface includes: `__builtin_snprintf`, `snprintf`.
- The tests commonly encode expectations through helper macros that emit sentinel calls, compare folded lengths, or attach warning directives to individual format strings.

## Control Flow
These files use helper macros to turn inferred `sprintf`/`snprintf` lengths and branch elimination into observable success/failure calls, or to verify which builtin calls may be replaced with cheaper helpers. The test harness is intentionally structured so the optimized dump reveals whether GCC proved exact lengths, lower/upper bounds, or preserved calls that must stay for correctness.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Semantic dependencies include GCC builtin handling for `__builtin_snprintf`.
- Target gating and environment assumptions: { dg-require-effective-target int32plus }; { dg-warning "too many arguments" "" { target *-*-* } .-1 }.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -Wformat -fdump-tree-optimized" }.

## Integration Points
- Integrates with the GCC testsuite as a compile-only or run-time regression that uses annotated warnings and dump scans to validate middle-end format reasoning.
- Warning annotations are part of the integration contract: line-local `dg-warning`, `dg-message`, or `dg-bogus` directives encode the expected user-facing diagnostics alongside optimization behavior.

## Risks
- The central risk is folding a formatted-output call too aggressively, which can lose failure behavior, checked-entry semantics, locale/encoding subtleties, or the exact warning text the testsuite expects.
- Target gating matters: removing or changing the effective-target assumptions could turn a valid middle-end regression into a spurious portability failure.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O2 -Wformat -fdump-tree-optimized" } | { dg-require-effective-target int32plus }.
- Primary verification signals: { dg-final { scan-tree-dump-times "snprintf" 46 "optimized"} }.
- Build-time signal also includes the inline diagnostic annotations attached to individual test calls or expressions.
