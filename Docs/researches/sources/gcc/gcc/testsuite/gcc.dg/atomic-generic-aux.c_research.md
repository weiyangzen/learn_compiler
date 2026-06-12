# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic-generic-aux.c

## Purpose
Supply a set of generic atomic functions to test the compiler make the calls properly. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is decomposed across 3 helper/test functions.

## Important APIs/Data Structures
Functions under test: bool __atomic_compare_exchange(size_t size, void *obj, void *expected, void *desired, int model1, int model2); void __atomic_load(size_t size, void *obj, void *ret, int model); void __atomic_store(size_t size, void *obj, void *val, int model).

## Control Flow
Defines 3 function(s): __atomic_compare_exchange, __atomic_load, __atomic_store. Observable branching/iteration constructs: if x2, return x1. Notable operations in the exercised path: __atomic builtins.

## Dependencies
Headers included: <stdlib.h>, <stdbool.h>, <string.h>. Compiler-specific dependencies: C11/GCC atomic builtins.

## Integration Points
Harness mode: compile. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Atomic builtin tests are sensitive to memory-order handling and backend lowering details across targets.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "-w" } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
