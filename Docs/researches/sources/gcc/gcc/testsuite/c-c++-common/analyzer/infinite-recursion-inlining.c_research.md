# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-recursion-inlining.c

## Purpose
A copy of infinite-recursion-2.c, to see what inlining does to the IR. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `test_direct`, `test_guarded`, `test_flipped_guard`, `test_param_variant`, `test_unguarded_param_variant`, `test_global_variant`, `test_while_do_predecrement_param`, `test_while_do_postdecrement_param`, ...

## Control flow
- `test_direct` (lines 12-15): recurses directly; expects diagnostics including `infinite-loop`.
- `test_guarded` (lines 17-21): recurses directly; has conditional branches that split analyzer state; expects diagnostics including `infinite-loop`.
- `test_flipped_guard` (lines 23-27): calls local helpers `test_guarded`; has conditional branches that split analyzer state.
- `test_param_variant` (lines 29-33): recurses directly; has conditional branches that split analyzer state.
- `test_unguarded_param_variant` (lines 35-38): recurses directly; expects diagnostics including `infinite-loop`.
- `test_global_variant` (lines 42-46): recurses directly; has conditional branches that split analyzer state.
- `test_while_do_predecrement_param` (lines 50-56): recurses directly; contains loop-driven path exploration.
- `test_while_do_postdecrement_param` (lines 61-67): recurses directly; contains loop-driven path exploration; expects diagnostics including `infinite recursion`.
- `test_do_while_predecrement_param` (lines 70-77): recurses directly; contains loop-driven path exploration.
- `test_do_while_postdecrement_param` (lines 82-89): recurses directly; contains loop-driven path exploration; expects diagnostics including `infinite recursion`.
- `test_partially_guarded_postdecrement` (lines 96-100): recurses directly; has conditional branches that split analyzer state; expects diagnostics including `infinite loop`.
- `test_partially_guarded_predecrement` (lines 102-106): recurses directly; has conditional branches that split analyzer state; expects diagnostics including `infinite loop`.
- Additional defined functions not expanded here: 1. The remaining routines continue the same analyzer scenario or generated support pattern.

## Dependencies
- Optimization level is part of the test contract and can affect inlining/path reconstruction

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- small changes in feasibility reasoning can easily flip these tests between true positives and suppressed warnings.

## Test/build signals
- Harness directives: `{ dg-additional-options "-O3" }`
- Expected warnings: `infinite-loop`, `infinite recursion`, `infinite loop`
