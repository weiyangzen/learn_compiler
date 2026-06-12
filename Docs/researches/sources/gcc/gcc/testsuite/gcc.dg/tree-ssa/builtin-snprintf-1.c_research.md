# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-snprintf-1.c

## Purpose
Exercises tree-SSA folding, range inference, and warning preservation around `snprintf` or related checked variants.

## Important APIs/Data Structures
- Builtins referenced directly: `__builtin_snprintf`.
- Relevant API surface includes: `__builtin_snprintf`.
- The tests commonly encode expectations through helper macros that emit sentinel calls, compare folded lengths, or attach warning directives to individual format strings.

## Control Flow
One function captures the return value of `__builtin_snprintf (0, 0, "%s", "abcdefgh")` and one discards it. The test checks that the builtin call is folded away completely when the output length is statically knowable.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Semantic dependencies include GCC builtin handling for `__builtin_snprintf`.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -fprintf-return-value -fdump-tree-optimized" }.

## Integration Points
- Integrates with the GCC testsuite as a compile-only or run-time regression that uses annotated warnings and dump scans to validate middle-end format reasoning.

## Risks
- The central risk is folding a formatted-output call too aggressively, which can lose failure behavior, checked-entry semantics, locale/encoding subtleties, or the exact warning text the testsuite expects.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O2 -fprintf-return-value -fdump-tree-optimized" }.
- Primary verification signals: { dg-final { scan-tree-dump-not "__builtin_snprintf" "optimized"} }.
