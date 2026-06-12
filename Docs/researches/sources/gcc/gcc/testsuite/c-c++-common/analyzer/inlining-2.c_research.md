# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/inlining-2.c

## Purpose
Verify that we can reconstruct fndecl and stack depth information after early inlining. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `__analyzer_foo`, `bar`
- Externally modeled APIs/calls: `__builtin_free`

## Control flow
- `__analyzer_foo` (lines 6-14): releases resources via `__builtin_free`; expects diagnostics including `double-'free' of 'q'`.
- `bar` (lines 16-21): calls local helpers `__analyzer_foo`.

## Dependencies
- Optimization level is part of the test contract and can affect inlining/path reconstruction

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior
- Depends on analyzer interaction with optimizer and inliner, especially diagnostic path reconstruction after early inlining

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- optimization and early inlining must preserve reconstructed call-stack metadata; regressions often appear as wrong depth/fndecl notes rather than missing core warnings.

## Test/build signals
- Harness directives: `{ dg-additional-options "-O2 -fdiagnostics-show-path-depths" }`
- Expected warnings: `double-'free' of 'q'`
- Path/event notes: `\\(3\\) first 'free' here \\(fndecl '__analyzer_foo', depth 2\\)`, `\\(3\\) first 'free' here \\(fndecl 'void __analyzer_foo\\(void\\*\\)', depth 2\\)`, `\\(4\\) second 'free' here; first 'free' was at \\(3\\) \\(fndecl '__analyzer_foo', depth 2\\)`, `\\(4\\) second 'free' here; first 'free' was at \\(3\\) \\(fndecl 'void __analyzer_foo\\(void\\*\\)', depth 2\\)`, `\\(1\\) entry to 'bar' \\(fndecl 'bar', depth 1\\)`, `\\(1\\) entry to 'bar' \\(fndecl 'void bar\\(void\\*\\)', depth 1\\)`
