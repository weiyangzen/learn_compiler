# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-recursion-alloca.c

## Purpose
This regression covers direct and mutual infinite-recursion detection. The functions are intentionally small so the warning depends on call-graph reasoning, path sensitivity, and recursion limits.

## Important APIs/data structures
- Defined functions: `test_alloca_1`, `test_alloca_2`, `test_alloca_3`, `test_alloca_4`
- Externally modeled APIs/calls: `__builtin_alloca`

## Control flow
- `test_alloca_1` (lines 3-7): recurses directly; expects diagnostics including `-Wanalyzer-infinite-recursion`.
- `test_alloca_2` (lines 9-13): recurses directly; expects diagnostics including `-Wanalyzer-infinite-recursion`.
- `test_alloca_3` (lines 15-19): calls local helpers `test_alloca_2`.
- `test_alloca_4` (lines 21-27): calls local helpers `test_alloca_2`; has conditional branches that split analyzer state.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- small changes in feasibility reasoning can easily flip these tests between true positives and suppressed warnings.

## Test/build signals
- Expected warnings: `-Wanalyzer-infinite-recursion`
