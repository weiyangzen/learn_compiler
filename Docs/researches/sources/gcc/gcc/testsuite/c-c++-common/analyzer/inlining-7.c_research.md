# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/inlining-7.c

## Purpose
Verify that we can reconstruct fndecl and stack depth information after early inlining. We want the reconstructed call/return hierarchy to show popping the stack back any further. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `depth_6`, `depth_5`, `depth_4`, `depth_3`, `depth_2`, `depth_1`
- Externally modeled APIs/calls: `__builtin_free`

## Control flow
- `depth_6` (lines 10-18): releases resources via `__builtin_free`; expects diagnostics including `double-'free' of 'p1'`.
- `depth_5` (lines 20-27): calls local helpers `depth_6`.
- `depth_4` (lines 29-36): calls local helpers `depth_5`.
- `depth_3` (lines 38-45): calls local helpers `depth_4`.
- `depth_2` (lines 47-52): calls local helpers `depth_3`.
- `depth_1` (lines 54-60): calls local helpers `depth_2`.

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
- Expected warnings: `double-'free' of 'p1'`
- Path/event notes: `\\(7\\) first 'free' here \\(fndecl 'depth_6', depth 6\\)`, `\\(7\\) first 'free' here \\(fndecl 'void depth_6\\(void\\*\\)', depth 6\\)`, `\\(11\\) second 'free' here; first 'free' was at \\(7\\) \\(fndecl 'depth_6', depth 6\\)`, `\\(11\\) second 'free' here; first 'free' was at \\(7\\) \\(fndecl 'void depth_6\\(void\\*\\)', depth 6\\)`, `\\(6\\) inlined call to 'depth_6' from 'depth_5' \\(fndecl 'depth_5', depth 5\\)`, `\\(6\\) inlined call to 'depth_6' from 'depth_5' \\(fndecl 'void depth_5\\(void\\*\\)', depth 5\\)`
