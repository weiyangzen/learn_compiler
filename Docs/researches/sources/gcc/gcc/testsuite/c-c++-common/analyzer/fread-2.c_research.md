# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/fread-2.c

## Purpose
This file exercises FILE-stream modeling in the analyzer. It checks how stream state, initialization, and lifetime facts propagate through common libc-style operations.

## Important APIs/data structures
- Defined functions: `test_1`, `test_2`
- Named structs/types in play: `struct S`
- Externally modeled APIs/calls: `fread`

## Control flow
- `test_1` (lines 16-21): touches I/O-style APIs such as `fread`; expects diagnostics including `track 's': no`.
- `test_2` (lines 25-31): touches I/O-style APIs such as `fread`; expects diagnostics including `track 's': yes`.

## Dependencies
- Headers: `"../../gcc.dg/analyzer/analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior
- Hooks directly into GCC analyzer resource/state-machine models for file descriptors or FILE streams

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.

## Test/build signals
- Harness directives: `{ dg-additional-options "-fdump-analyzer-untracked" }`
- Expected warnings: `track 's': no`, `track 's': yes`
