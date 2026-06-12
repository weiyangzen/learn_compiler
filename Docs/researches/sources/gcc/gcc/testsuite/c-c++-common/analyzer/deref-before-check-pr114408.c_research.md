# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/deref-before-check-pr114408.c

## Purpose
This regression targets the analyzer's dereference-before-check logic. It encodes a previously troublesome real-world pattern and asserts that a later NULL check must not trigger a spurious diagnostic once the pointer has already been used in a way that constrains the state.

## Important APIs/data structures
- Defined functions: `test_1`, `test_2`
- Externally modeled APIs/calls: `unknown_returns`, `__builtin_strcmp`, `unknown_noreturn`

## Control flow
- `test_1` (lines 4-12): has conditional branches that split analyzer state; expects diagnostics including `check of 'p' for NULL after already dereferencing it`.
- `test_2` (lines 14-22): has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `check of 'p' for NULL after already dereferencing it`.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.

## Test/build signals
- Expected warnings: `check of 'p' for NULL after already dereferencing it`
- Forbidden diagnostics: `check of 'p' for NULL after already dereferencing it`
- Path/event notes: `pointer 'p' is dereferenced here`
