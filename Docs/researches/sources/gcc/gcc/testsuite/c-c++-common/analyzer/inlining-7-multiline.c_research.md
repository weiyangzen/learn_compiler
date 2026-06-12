# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/inlining-7-multiline.c

## Purpose
As per inlining-7.c, but testing how the ASCII art version of the path looks. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `depth_6`, `depth_5`, `depth_4`, `depth_3`, `depth_2`, `depth_1`
- Externally modeled APIs/calls: `__builtin_free`

## Control flow
- `depth_6` (lines 7-11): releases resources via `__builtin_free`; expects diagnostics including `double-'free' of 'p1'`.
- `depth_5` (lines 13-17): calls local helpers `depth_6`.
- `depth_4` (lines 19-23): calls local helpers `depth_5`.
- `depth_3` (lines 25-30): calls local helpers `depth_4`.
- `depth_2` (lines 32-36): calls local helpers `depth_3`.
- `depth_1` (lines 38-42): calls local helpers `depth_2`.

## Dependencies
- Optimization level is part of the test contract and can affect inlining/path reconstruction

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior
- Depends on analyzer interaction with optimizer and inliner, especially diagnostic path reconstruction after early inlining

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- optimization and early inlining must preserve reconstructed call-stack metadata; regressions often appear as wrong depth/fndecl notes rather than missing core warnings.

## Test/build signals
- Harness directives: `{ dg-additional-options "-O2 -fdiagnostics-show-path-depths" }`; `{ dg-additional-options "-fdiagnostics-path-format=inline-events -fdiagnostics-show-caret" }`
- Expected warnings: `double-'free' of 'p1'`
