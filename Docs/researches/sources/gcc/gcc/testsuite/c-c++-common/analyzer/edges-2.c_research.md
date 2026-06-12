# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/edges-2.c

## Purpose
This file is a focused analyzer diagnostic regression that locks in the warning behavior for a very small source pattern.

## Important APIs/data structures
- Defined functions: `test`
- Externally modeled APIs/calls: `malloc`, `foo`, `bar`, `free`

## Control flow
- `test` (lines 12-24): acquires resources via `malloc`; releases resources via `free`; contains loop-driven path exploration; has conditional branches that split analyzer state; expects diagnostics including `double-'free' of 'p'`.

## Dependencies
- Headers: `<stdlib.h>`
- Requires a hosted libc/libstdc++ environment for the modeled runtime calls
- Forces `-fno-exceptions`, usually to avoid target-specific EH interactions in analyzer paths

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- target and runtime availability gates matter here, so portability issues can hide or expose failures depending on the host configuration.

## Test/build signals
- Harness directives: `{ dg-skip-if "requires hosted libstdc++ for stdlib malloc" { ! hostedlib } }`; `{ dg-additional-options "-fno-exceptions" }`
- Expected warnings: `double-'free' of 'p'`
- Path/event notes: `allocated here`, `following 'true' branch`, `first 'free' here`
