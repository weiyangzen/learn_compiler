# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/gzio.c

## Purpose
This file is a focused false-positive regression that keeps a previously misdiagnosed pattern in the testsuite.

## Important APIs/data structures
- Defined functions: `gz_open`, `gzopen`
- Named structs/types in play: `struct z_stream_s`, `struct gz_stream`
- Externally modeled APIs/calls: `malloc`

## Control flow
- `gz_open` (lines 12-15): acquires resources via `malloc`; uses `dg-bogus` checks to forbid false positives such as `leak`.
- `gzopen` (lines 16-19): calls local helpers `gz_open`.

## Dependencies
- Headers: `<stdlib.h>`
- Requires a hosted libc/libstdc++ environment for the modeled runtime calls

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.
- target and runtime availability gates matter here, so portability issues can hide or expose failures depending on the host configuration.

## Test/build signals
- Harness directives: `{ dg-skip-if "requires hosted libstdc++ for stdlib malloc" { ! hostedlib } }`
- Forbidden diagnostics: `leak`
