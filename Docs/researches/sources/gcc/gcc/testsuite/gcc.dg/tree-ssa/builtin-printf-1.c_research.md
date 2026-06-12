# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-printf-1.c

## Purpose
Checks folding of constant-shape `printf` calls into cheaper output helpers such as `puts` and `putchar`, while leaving unfriendly cases alone.

## Important APIs/Data Structures
- Relevant API surface includes: `printf`.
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
- Primary verification signals: { dg-final { scan-tree-dump "vi0.*printf.*\"hello\".*vi1" "optimized"} } | { dg-final { scan-tree-dump "vi1.*puts.*\"hello\".*vi2" "optimized"} } | { dg-final { scan-tree-dump "vi2.*putchar.*vi3" "optimized"} } | { dg-final { scan-tree-dump "vi3 ={v} 0\[^\(\)\]*vi4 ={v} 0" "optimized"} } | { dg-final { scan-tree-dump "vi4.*printf.*\"hello\".*vi5" "optimized"} } | { dg-final { scan-tree-dump "vi5.*puts.*\"hello\".*vi6" "optimized"} }.
