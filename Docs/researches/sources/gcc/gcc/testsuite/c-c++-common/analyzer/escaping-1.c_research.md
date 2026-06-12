# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/escaping-1.c

## Purpose
This file is a focused analyzer diagnostic regression that locks in the warning behavior for a very small source pattern.

## Important APIs/data structures
- Defined functions: `test_1`
- Externally modeled APIs/calls: `__analyzer_dump_escaped`, `unknown_fn`

## Control flow
- `test_1` (lines 7-25): expects diagnostics including `escaped: 0: `, `escaped: 1: 'local_1'`.

## Dependencies
- Headers: `"../../gcc.dg/analyzer/analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.

## Test/build signals
- Expected warnings: `escaped: 0: `, `escaped: 1: 'local_1'`, `escaped: 2: 'local_1', 'only_used_by_test_1'`
