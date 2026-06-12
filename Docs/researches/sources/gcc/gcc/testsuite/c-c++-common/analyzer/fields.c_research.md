# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/fields.c

## Purpose
This file is a focused false-positive regression that keeps a previously misdiagnosed pattern in the testsuite.

## Important APIs/data structures
- Defined functions: `recvauth_common`
- Named structs/types in play: `struct _krb5_data`, `struct _krb5_error`
- Externally modeled APIs/calls: `error_message`, `strlen`, `malloc`, `free`

## Control flow
- `recvauth_common` (lines 26-41): acquires resources via `malloc`; releases resources via `free`; uses `goto`-based cleanup; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `leak`.

## Dependencies
- There are no unusual build-time dependencies beyond normal GCC testsuite compilation for this C source

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.

## Test/build signals
- Forbidden diagnostics: `leak`
