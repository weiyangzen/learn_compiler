# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-recursion-4-limited-buggy.c

## Purpose
A two-deep mutual recursion, and failing to walk a list, suitable depth limit). In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `bar`, `foo`
- Named structs/types in play: `struct node`

## Control flow
- `bar` (lines 14-17): calls local helpers `foo`; uses `dg-bogus` checks to forbid false positives such as `infinite recursion`.
- `foo` (lines 19-25): calls local helpers `bar`; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `infinite recursion`.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.
- small changes in feasibility reasoning can easily flip these tests between true positives and suppressed warnings.

## Test/build signals
- Harness directives: `{ dg-additional-options "-fno-analyzer-call-summaries -Wno-analyzer-too-complex" }`
- Forbidden diagnostics: `infinite recursion`
