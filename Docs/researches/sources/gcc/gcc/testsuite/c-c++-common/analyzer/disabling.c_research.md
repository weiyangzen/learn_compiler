# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/disabling.c

## Purpose
Verify that we can override -fanalyzer with -fno-analyzer. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `test`
- Externally modeled APIs/calls: `free`

## Control flow
- `test` (lines 8-12): releases resources via `free`; uses `dg-bogus` checks to forbid false positives such as `free`.

## Dependencies
- Headers: `<stdlib.h>`
- Requires a hosted libc/libstdc++ environment for the modeled runtime calls

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.
- target and runtime availability gates matter here, so portability issues can hide or expose failures depending on the host configuration.

## Test/build signals
- Harness directives: `{ dg-skip-if "requires hosted libstdc++ for stdlib free" { ! hostedlib } }`; `{ dg-additional-options "-fno-analyzer" }`
- Forbidden diagnostics: `free`
