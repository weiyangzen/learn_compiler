# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-snprintf-4.c

PR context: `tree-optimization/87096`.

## Purpose
Exercises tree-SSA folding, range inference, and warning preservation around `snprintf` or related checked variants.

## Important APIs/Data Structures
- Preprocessor scaffolding: `CAT`, `CONCAT`, `ELIM`, `FAIL`, `FAILNAME`, `KEEP`, `WARN`, `sink`.
- Builtins referenced directly: `__builtin_va_list`.
- Local/standard includes relied on by the test: `"../range.h"`.
- Relevant API surface includes: `snprintf`, `vsnprintf`.
- The tests commonly encode expectations through helper macros that emit sentinel calls, compare folded lengths, or attach warning directives to individual format strings.

## Control Flow
Depending on the file, the control flow either compares inferred output lengths against constants, emits sentinel calls when elimination should or should not happen, or checks that known-format calls fold to constants or simpler library operations. The final dump directives determine whether the pass retained or eliminated those paths correctly.

## Dependencies
- Source-level include dependencies: `"../range.h"`.
- Semantic dependencies include GCC builtin handling for `__builtin_va_list`.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -Wall -fdump-tree-optimized -ftrack-macro-expansion=0" }.

## Integration Points
- Integrates with the GCC testsuite as a compile-only or run-time regression that uses annotated warnings and dump scans to validate middle-end format reasoning.
- Warning annotations are part of the integration contract: line-local `dg-warning`, `dg-message`, or `dg-bogus` directives encode the expected user-facing diagnostics alongside optimization behavior.

## Risks
- The central risk is folding a formatted-output call too aggressively, which can lose failure behavior, checked-entry semantics, locale/encoding subtleties, or the exact warning text the testsuite expects.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O2 -Wall -fdump-tree-optimized -ftrack-macro-expansion=0" }.
- Primary verification signals: { dg-final { scan-tree-dump-times " = snprintf" 12 "optimized"} } | { dg-final { scan-tree-dump-times " = vsnprintf" 12 "optimized"} }.
- Build-time signal also includes the inline diagnostic annotations attached to individual test calls or expressions.
