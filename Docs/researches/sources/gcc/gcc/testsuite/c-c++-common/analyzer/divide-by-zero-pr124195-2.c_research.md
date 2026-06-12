# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/divide-by-zero-pr124195-2.c

## Purpose
This file checks division and modulo-by-zero detection. The cases are intentionally tiny so the expected warning comes only from value propagation, not from unrelated control-flow noise.

## Important APIs/data structures
- Defined functions: `foo`

## Control flow
- `foo` (lines 3-9): expects diagnostics including `division by zero \\\[-Wdiv-by-zero\\\]`, `division by zero \\\[-Wanalyzer-div-by-zero\\\]`.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.

## Test/build signals
- Expected warnings: `division by zero \\\[-Wdiv-by-zero\\\]`, `division by zero \\\[-Wanalyzer-div-by-zero\\\]`
