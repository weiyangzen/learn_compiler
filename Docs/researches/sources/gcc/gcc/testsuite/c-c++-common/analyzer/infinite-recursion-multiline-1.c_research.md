# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-recursion-multiline-1.c

## Purpose
Integration test of how the execution path looks for -Wanalyzer-infinite-recursion. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `foo`

## Control flow
- `foo` (lines 7-11): recurses directly; has conditional branches that split analyzer state; expects diagnostics including `infinite recursion`.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- small changes in feasibility reasoning can easily flip these tests between true positives and suppressed warnings.

## Test/build signals
- Harness directives: `{ dg-additional-options "-fdiagnostics-show-path-depths" }`; `{ dg-additional-options "-fdiagnostics-path-format=inline-events -fdiagnostics-show-caret" }`
- Expected warnings: `infinite recursion`
