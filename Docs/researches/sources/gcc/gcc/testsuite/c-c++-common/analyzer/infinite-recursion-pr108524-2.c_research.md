# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-recursion-pr108524-2.c

## Purpose
This regression covers direct and mutual infinite-recursion detection. The functions are intentionally small so the warning depends on call-graph reasoning, path sensitivity, and recursion limits.

## Important APIs/data structures
- Defined functions: `test_1`, `test_2_if`, `test_2_switch`, `test_2_if_compound`, `test_3`, `test_4`, `test_5`, `test_6`, ...
- Named structs/types in play: `struct st1`, `struct st2`
- Externally modeled APIs/calls: `foo`, `bar`, `__builtin_malloc`, `__builtin_free`

## Control flow
- `test_1` (lines 6-9): recurses directly; expects diagnostics including `infinite recursion`.
- `test_2_if` (lines 11-15): recurses directly; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `infinite recursion`.
- `test_2_switch` (lines 17-27): recurses directly; uses `dg-bogus` checks to forbid false positives such as `infinite recursion`.
- `test_2_if_compound` (lines 29-33): recurses directly; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `infinite recursion`.
- `test_3` (lines 35-41): recurses directly; expects diagnostics including `infinite recursion`.
- `test_4` (lines 48-52): recurses directly; has conditional branches that split analyzer state; expects diagnostics including `infinite recursion`.
- `test_5` (lines 54-58): recurses directly; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `infinite recursion`.
- `test_6` (lines 63-71): acquires resources via `__builtin_malloc`; releases resources via `__builtin_free`; recurses directly; has conditional branches that split analyzer state.
- `test_7` (lines 73-79): acquires resources via `__builtin_malloc`; releases resources via `__builtin_free`; recurses directly; expects diagnostics including `dereference of possibly-NULL 'q'`.
- `test_switch_1` (lines 81-97): recurses directly; expects diagnostics including `infinite recursion`.
- `test_switch_2` (lines 99-113): recurses directly; expects diagnostics including `infinite recursion`.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.
- there are known weak spots recorded with `xfail`, so future fixes may require expectation updates rather than source changes.
- small changes in feasibility reasoning can easily flip these tests between true positives and suppressed warnings.

## Test/build signals
- Expected warnings: `infinite recursion`, `dereference of possibly-NULL 'q'`
- Forbidden diagnostics: `infinite recursion`
