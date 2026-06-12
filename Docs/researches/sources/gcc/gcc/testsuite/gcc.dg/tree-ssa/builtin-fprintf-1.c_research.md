# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-fprintf-1.c

## Purpose
Checks folding of constant-shape `fprintf` calls into cheaper libc primitives such as `fwrite` or `fputc`, while preserving non-foldable format calls.

## Important APIs/Data Structures
- Relevant API surface includes: `fprintf`.
- The tests commonly encode expectations through helper macros that emit sentinel calls, compare folded lengths, or attach warning directives to individual format strings.

## Control Flow
A single `test` function sequences many formatted-output calls separated by volatile stores. The volatile variables create stable anchors in the dump so the test can check which calls were rewritten to helpers like `puts`, `putchar`, `fwrite`, or `fputc`, and which calls remain as the original formatted API.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -fdump-tree-optimized" }.

## Integration Points
- Integrates with the GCC testsuite as a compile-only or run-time regression that uses annotated warnings and dump scans to validate middle-end format reasoning.

## Risks
- The central risk is folding a formatted-output call too aggressively, which can lose failure behavior, checked-entry semantics, locale/encoding subtleties, or the exact warning text the testsuite expects.
- Use of `volatile` anchors means minor optimizer reorderings can invalidate the intended observation points if a pass stops respecting those anchors in the same way.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O2 -fdump-tree-optimized" }.
- Primary verification signals: { dg-final { scan-tree-dump "vi0.*fwrite.*\"hello\".*1, 5, fp.*vi1" "optimized"} } | { dg-final { scan-tree-dump "vi1.*fwrite.*\"hello\\\\n\".*1, 6, fp.*vi2" "optimized"} } | { dg-final { scan-tree-dump "vi2.*fputc.*fp.*vi3" "optimized"} } | { dg-final { scan-tree-dump "vi3 ={v} 0\[^\(\)\]*vi4 ={v} 0" "optimized"} } | { dg-final { scan-tree-dump "vi4.*fwrite.*\"hello\".*1, 5, fp.*vi5" "optimized"} } | { dg-final { scan-tree-dump "vi5.*fwrite.*\"hello\\\\n\".*1, 6, fp.*vi6" "optimized"} }.
