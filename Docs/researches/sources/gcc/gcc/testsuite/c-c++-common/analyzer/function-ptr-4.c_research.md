# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/function-ptr-4.c

## Purpose
Test to see if the analyzer detect and analyze calls via function pointers or not. In practice this file acts as a focused GCC analyzer regression that locks in the expected diagnostic behavior for this reduced example.

## Important APIs/data structures
- Defined functions: `fun`, `single_call`, `double_call`
- Externally modeled APIs/calls: `free`, `malloc`, `void`

## Control flow
- `fun` (lines 8-11): releases resources via `free`; expects diagnostics including `double-'free' of 'int_ptr'`.
- `single_call` (lines 13-18): acquires resources via `malloc`.
- `double_call` (lines 20-26): acquires resources via `malloc`.

## Dependencies
- Headers: `<stdlib.h>`
- Requires a hosted libc/libstdc++ environment for the modeled runtime calls

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- target and runtime availability gates matter here, so portability issues can hide or expose failures depending on the host configuration.

## Test/build signals
- Harness directives: `{ dg-skip-if "requires hosted libstdc++ for stdlib free" { ! hostedlib } }`
- Expected warnings: `double-'free' of 'int_ptr'`
- Path/event notes: `calling 'fun' from 'double_call'`
