# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/error-uninit.c

## Purpose
Verify that we check for uninitialized values passed to functions that we have special-cased region-model handling for. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `test_uninit_status`, `test_uninit_errnum`, `test_uninit_fmt`, `test_uninit_vargs`
- Externally modeled APIs/calls: `error`

## Control flow
- `test_uninit_status` (lines 7-11): expects diagnostics including `use of uninitialized value 'st'`.
- `test_uninit_errnum` (lines 13-17): expects diagnostics including `use of uninitialized value 'num'`.
- `test_uninit_fmt` (lines 19-23): expects diagnostics including `use of uninitialized value 'fmt'`.
- `test_uninit_vargs` (lines 25-29): expects diagnostics including `use of uninitialized value 'arg'`.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.

## Test/build signals
- Expected warnings: `use of uninitialized value 'st'`, `use of uninitialized value 'num'`, `use of uninitialized value 'fmt'`, `use of uninitialized value 'arg'`
