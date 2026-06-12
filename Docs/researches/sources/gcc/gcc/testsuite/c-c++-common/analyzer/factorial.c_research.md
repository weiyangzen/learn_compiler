# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/factorial.c

## Purpose
This file is a compact recursion/control-flow test used to keep analyzer reasoning stable on classic textbook code.

## Important APIs/data structures
- Defined functions: `factorial`

## Control flow
- `factorial` (lines 1-7): recurses directly; has conditional branches that split analyzer state.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- the file is intentionally small, so even minor modeling changes in the targeted state machine or value-propagation rule can change the observed outcome.

## Test/build signals
- The file is mainly a compile-time smoke/regression case with no explicit warning annotations.
