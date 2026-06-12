# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/infinite-recursion-variadic.c

## Purpose
This regression covers direct and mutual infinite-recursion detection. The functions are intentionally small so the warning depends on call-graph reasoning, path sensitivity, and recursion limits.

## Important APIs/data structures
- Defined functions: `test_variadic_1`, `test_variadic_2`, `test_variadic_3`, `test_variadic_4`
- Externally modeled APIs/calls: `__builtin_va_start`, `__builtin_va_arg`, `__builtin_va_end`

## Control flow
- `test_variadic_1` (lines 1-15): contains loop-driven path exploration.
- `test_variadic_2` (lines 17-20): recurses directly; expects diagnostics including `-Wanalyzer-infinite-recursion`.
- `test_variadic_3` (lines 22-27): recurses directly; has conditional branches that split analyzer state; expects diagnostics including `-Wanalyzer-infinite-recursion`.
- `test_variadic_4` (lines 29-34): recurses directly; has conditional branches that split analyzer state.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- small changes in feasibility reasoning can easily flip these tests between true positives and suppressed warnings.

## Test/build signals
- Expected warnings: `-Wanalyzer-infinite-recursion`
- Path/event notes: `when 'n > 0'`
