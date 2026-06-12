# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/divide-by-zero-3.c

## Purpose
This file checks division and modulo-by-zero detection. The cases are intentionally tiny so the expected warning comes only from value propagation, not from unrelated control-flow noise.

## Important APIs/data structures
- Defined functions: `test`
- Externally modeled APIs/calls: `get_value`

## Control flow
- `test` (lines 6-19): has conditional branches that split analyzer state; expects diagnostics including `division by zero`.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.

## Test/build signals
- Harness directives: `{ dg-additional-options "-fno-analyzer-state-merge" }`
- Expected warnings: `division by zero`
- Forbidden diagnostics: `value originates here`
- Path/event notes: `value originates here`
