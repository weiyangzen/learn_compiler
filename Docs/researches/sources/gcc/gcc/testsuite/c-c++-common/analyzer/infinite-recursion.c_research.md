# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-recursion.c

## Purpose
This regression covers direct and mutual infinite-recursion detection. The functions are intentionally small so the warning depends on call-graph reasoning, path sensitivity, and recursion limits.

## Important APIs/data structures
- Defined functions: `test`, `mutual_test_1`, `mutual_test_2`, `mutual_test_3`, `mutual_test_4`
- Externally modeled APIs/calls: `marker_A`, `marker_B`, `marker_C`, `marker_D`

## Control flow
- `test` (lines 8-22): recurses directly; has conditional branches that split analyzer state; expects diagnostics including `infinite recursion`.
- `mutual_test_1` (lines 31-36): calls local helpers `mutual_test_2`; has conditional branches that split analyzer state; expects diagnostics including `infinite recursion`.
- `mutual_test_2` (lines 38-43): calls local helpers `mutual_test_3`; has conditional branches that split analyzer state; expects diagnostics including `infinite recursion`.
- `mutual_test_3` (lines 45-50): calls local helpers `mutual_test_4`; has conditional branches that split analyzer state; expects diagnostics including `infinite recursion`.
- `mutual_test_4` (lines 52-57): calls local helpers `mutual_test_1`; has conditional branches that split analyzer state; expects diagnostics including `infinite recursion`.

## Dependencies
- Forces `-fno-exceptions`, usually to avoid target-specific EH interactions in analyzer paths

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- small changes in feasibility reasoning can easily flip these tests between true positives and suppressed warnings.

## Test/build signals
- Harness directives: `{ dg-additional-options "-fno-exceptions" }`
- Expected warnings: `infinite recursion`
