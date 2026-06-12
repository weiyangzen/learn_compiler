# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/inlining-4-multiline.c

## Purpose
As per inlining-4.c, but testing how the ASCII art version of the path looks. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `inner`, `middle`, `outer`

## Control flow
- `inner` (lines 10-16): has conditional branches that split analyzer state.
- `middle` (lines 18-22): calls local helpers `inner`.
- `outer` (lines 24-28): calls local helpers `middle`; expects diagnostics including `dereference of NULL`.

## Dependencies
- Headers: `"../../gcc.dg/analyzer/analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers
- Optimization level is part of the test contract and can affect inlining/path reconstruction

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior
- Depends on analyzer interaction with optimizer and inliner, especially diagnostic path reconstruction after early inlining

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- optimization and early inlining must preserve reconstructed call-stack metadata; regressions often appear as wrong depth/fndecl notes rather than missing core warnings.

## Test/build signals
- Harness directives: `{ dg-additional-options "-O2 -fdiagnostics-show-path-depths" }`; `{ dg-additional-options "-fdiagnostics-path-format=inline-events -fdiagnostics-show-caret" }`
- Expected warnings: `dereference of NULL`
