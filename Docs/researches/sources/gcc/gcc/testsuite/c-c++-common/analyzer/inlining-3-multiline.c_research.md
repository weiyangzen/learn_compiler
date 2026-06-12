# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/inlining-3-multiline.c

## Purpose
As per inlining-3.c, but testing how the ASCII art version of the path looks. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `get_input_file_name`, `test`
- Named structs/types in play: `struct input_file_st`
- Externally modeled APIs/calls: `__builtin_strlen`

## Control flow
- `get_input_file_name` (lines 17-23): has conditional branches that split analyzer state.
- `test` (lines 25-30): calls local helpers `get_input_file_name`; expects diagnostics including `use of NULL`.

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
- Expected warnings: `use of NULL`
