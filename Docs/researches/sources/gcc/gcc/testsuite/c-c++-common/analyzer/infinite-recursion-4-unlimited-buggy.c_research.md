# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-recursion-4-unlimited-buggy.c

## Purpose
A two-deep mutual recursion, with no limit, and failing to walk the list, thus leading to an infinite recursion. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `bar`, `foo`
- Named structs/types in play: `struct node`

## Control flow
- `bar` (lines 13-16): calls local helpers `foo`; expects diagnostics including `infinite recursion`.
- `foo` (lines 18-23): calls local helpers `bar`; has conditional branches that split analyzer state; expects diagnostics including `infinite recursion`.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- small changes in feasibility reasoning can easily flip these tests between true positives and suppressed warnings.

## Test/build signals
- Harness directives: `{ dg-additional-options "-fno-analyzer-call-summaries -Wno-analyzer-too-complex" }`
- Expected warnings: `infinite recursion`
