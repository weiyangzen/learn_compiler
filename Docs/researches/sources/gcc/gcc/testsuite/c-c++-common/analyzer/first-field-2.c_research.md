# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/first-field-2.c

## Purpose
A toy re-implementation of CPython's object model. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `alloc_obj`
- Named structs/types in play: `struct base_obj`, `struct string_obj`
- Analyzer intrinsics: `__analyzer_eval`
- Externally modeled APIs/calls: `strlen`, `malloc`

## Control flow
- `alloc_obj` (lines 25-35): uses `__analyzer_eval` to pin expected lattice facts; acquires resources via `malloc`; has conditional branches that split analyzer state; expects diagnostics including `TRUE`.

## Dependencies
- Headers: `<stdlib.h>`, `<string.h>`, `"../../gcc.dg/analyzer/analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers
- Requires a hosted libc/libstdc++ environment for the modeled runtime calls

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- target and runtime availability gates matter here, so portability issues can hide or expose failures depending on the host configuration.

## Test/build signals
- Harness directives: `{ dg-skip-if "requires hosted libstdc++ for stdlib malloc" { ! hostedlib } }`
- Expected warnings: `TRUE`
