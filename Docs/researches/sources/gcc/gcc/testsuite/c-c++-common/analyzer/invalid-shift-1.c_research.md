# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/invalid-shift-1.c

## Purpose
PR tree-optimization/97424. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `_dl_hwcaps_subdirs_build_bitmask`, `f2`, `op3`, `test_3`, `op4`, `test_4`
- Externally modeled APIs/calls: `f1`

## Control flow
- `_dl_hwcaps_subdirs_build_bitmask` (lines 5-19): has conditional branches that split analyzer state.
- `f2` (lines 23-28): calls local helpers `_dl_hwcaps_subdirs_build_bitmask`.
- `op3` (lines 30-30): is intentionally small and mostly checks that this construct compiles under the analyzer.
- `test_3` (lines 33-33): calls local helpers `op3`.
- `op4` (lines 35-35): is intentionally small and mostly checks that this construct compiles under the analyzer.
- `test_4` (lines 36-36): calls local helpers `op4`.

## Dependencies
- Headers: `<stdint.h>`

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- the file is intentionally small, so even minor modeling changes in the targeted state machine or value-propagation rule can change the observed outcome.

## Test/build signals
- Path/event notes: `shift by count \\('33'\\) >= precision of type \\('\[0-9\]+'\\)`, `shift by negative count \\('-1'\\)`, `55: entry to 'op3' with problematic value for 'c'`, `passing problematic value from 'test_3' to 'op3' via parameter 2`
