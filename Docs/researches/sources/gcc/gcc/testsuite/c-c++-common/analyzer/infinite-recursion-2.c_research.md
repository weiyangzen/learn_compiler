# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-recursion-2.c

## Purpose
This regression covers direct and mutual infinite-recursion detection. The functions are intentionally small so the warning depends on call-graph reasoning, path sensitivity, and recursion limits.

## Important APIs/data structures
- Defined functions: `test_direct`, `test_guarded`, `test_flipped_guard`, `test_param_variant`, `test_unguarded_param_variant`, `test_global_variant`, `test_while_do_predecrement_param`, `test_while_do_postdecrement_param`, ...

## Control flow
- `test_direct` (lines 1-4): recurses directly; expects diagnostics including `infinite recursion`.
- `test_guarded` (lines 6-10): recurses directly; has conditional branches that split analyzer state; expects diagnostics including `infinite recursion`.
- `test_flipped_guard` (lines 12-16): calls local helpers `test_guarded`; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `infinite recursion`.
- `test_param_variant` (lines 18-22): recurses directly; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `infinite recursion`.
- `test_unguarded_param_variant` (lines 24-30): recurses directly; expects diagnostics including `infinite recursion`.
- `test_global_variant` (lines 34-38): recurses directly; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `infinite recursion`.
- `test_while_do_predecrement_param` (lines 42-48): recurses directly; contains loop-driven path exploration; uses `dg-bogus` checks to forbid false positives such as `infinite recursion`.
- `test_while_do_postdecrement_param` (lines 53-59): recurses directly; contains loop-driven path exploration; expects diagnostics including `infinite recursion`.
- `test_do_while_predecrement_param` (lines 62-69): recurses directly; contains loop-driven path exploration; uses `dg-bogus` checks to forbid false positives such as `infinite recursion`.
- `test_do_while_postdecrement_param` (lines 74-81): recurses directly; contains loop-driven path exploration; expects diagnostics including `infinite recursion`.
- `test_partially_guarded_postdecrement` (lines 87-93): recurses directly; has conditional branches that split analyzer state; expects diagnostics including `infinite recursion`.
- `test_partially_guarded_predecrement` (lines 95-101): recurses directly; has conditional branches that split analyzer state; expects diagnostics including `infinite recursion`.
- Additional defined functions not expanded here: 1. The remaining routines continue the same analyzer scenario or generated support pattern.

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
- Expected warnings: `infinite recursion`
- Forbidden diagnostics: `infinite recursion`
- Path/event notes: `when 'flag != 0'`
