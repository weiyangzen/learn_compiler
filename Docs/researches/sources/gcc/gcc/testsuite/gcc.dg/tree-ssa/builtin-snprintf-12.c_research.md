# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-snprintf-12.c

PR context: `middle-end/100732`.

## Purpose
Exercises tree-SSA folding, range inference, and warning preservation around `snprintf` or related checked variants.

## Important APIs/Data Structures
- Preprocessor scaffolding: `snprintf`.
- Builtins referenced directly: `__builtin___snprintf_chk`.
- Relevant API surface includes: `__builtin___snprintf_chk`, `snprintf`.
- The tests commonly encode expectations through helper macros that emit sentinel calls, compare folded lengths, or attach warning directives to individual format strings.

## Control Flow
Depending on the file, the control flow either compares inferred output lengths against constants, emits sentinel calls when elimination should or should not happen, or checks that known-format calls fold to constants or simpler library operations. The final dump directives determine whether the pass retained or eliminated those paths correctly.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Semantic dependencies include GCC builtin handling for `__builtin___snprintf_chk`.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -Wall -fdump-tree-optimized" }.

## Integration Points
- Integrates with the GCC testsuite as a compile-only or run-time regression that uses annotated warnings and dump scans to validate middle-end format reasoning.
- Warning annotations are part of the integration contract: line-local `dg-warning`, `dg-message`, or `dg-bogus` directives encode the expected user-facing diagnostics alongside optimization behavior.

## Risks
- The central risk is folding a formatted-output call too aggressively, which can lose failure behavior, checked-entry semantics, locale/encoding subtleties, or the exact warning text the testsuite expects.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O2 -Wall -fdump-tree-optimized" }.
- Primary verification signals: { dg-final { scan-tree-dump-times "snprintf_chk" 4 "optimized" } } | { dg-final { scan-tree-dump-not "strcpy" "optimized" } }.
- Build-time signal also includes the inline diagnostic annotations attached to individual test calls or expressions.
