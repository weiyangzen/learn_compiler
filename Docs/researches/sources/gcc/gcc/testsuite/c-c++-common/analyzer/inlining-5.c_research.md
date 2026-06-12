# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/inlining-5.c

## Purpose
Verify that we can reconstruct fndecl and stack depth information after early inlining. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `inner`, `middle`, `outer`
- Externally modeled APIs/calls: `__builtin_free`

## Control flow
- `inner` (lines 6-12): releases resources via `__builtin_free`; expects diagnostics including `double-'free' of 'r'`.
- `middle` (lines 14-21): releases resources via `__builtin_free`; calls local helpers `inner`.
- `outer` (lines 23-29): calls local helpers `middle`.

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
- Expected warnings: `double-'free' of 'r'`
- Path/event notes: `\\(5\\) second 'free' here; first 'free' was at \\(3\\) \\(fndecl 'inner', depth 3\\)`, `\\(5\\) second 'free' here; first 'free' was at \\(3\\) \\(fndecl 'void inner\\(void\\*\\)', depth 3\\)`, `\\(3\\) first 'free' here \\(fndecl 'middle', depth 2\\)`, `\\(3\\) first 'free' here \\(fndecl 'void middle\\(void\\*\\)', depth 2\\)`, `\\(4\\) inlined call to 'inner' from 'middle' \\(fndecl 'middle', depth 2\\)`, `\\(4\\) inlined call to 'inner' from 'middle' \\(fndecl 'void middle\\(void\\*\\)', depth 2\\)`
