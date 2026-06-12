# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/function-ptr-3.c

## Purpose
This file checks function-pointer call modeling, especially null targets and partially initialized callback tables. The expected outcomes depend on interprocedural value tracking rather than on direct syntax-only warnings.

## Important APIs/data structures
- Defined functions: `test`
- Named structs/types in play: `struct callbacks`

## Control flow
- `test` (lines 14-19): is intentionally small and mostly checks that this construct compiles under the analyzer.

## Dependencies
- Headers: `<stdlib.h>`
- Requires a hosted libc/libstdc++ environment for the modeled runtime calls

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- target and runtime availability gates matter here, so portability issues can hide or expose failures depending on the host configuration.

## Test/build signals
- Harness directives: `{ dg-skip-if "requires hosted libstdc++ for stdlib size_t" { ! hostedlib } }`
