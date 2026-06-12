# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/feasibility-2.c

## Purpose
Verify that -fno-analyzer-feasibility works. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `test_1`
- Analyzer intrinsics: `__analyzer_dump_path`

## Control flow
- `test_1` (lines 6-20): contains `__analyzer_dump_path` as an infeasible-path sentinel; has conditional branches that split analyzer state.

## Dependencies
- Headers: `"analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- the file is intentionally small, so even minor modeling changes in the targeted state machine or value-propagation rule can change the observed outcome.

## Test/build signals
- Harness directives: `{ dg-additional-options "-fno-analyzer-feasibility" }`
- Path/event notes: `note: path`, `infeasible`
