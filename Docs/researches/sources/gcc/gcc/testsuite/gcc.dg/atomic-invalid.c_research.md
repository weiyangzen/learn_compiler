# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic-invalid.c

## Purpose
Test __atomic routines for invalid memory model errors. This only needs to be tested on a single size. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is driven mainly through `main`.

## Important APIs/Data Structures
Functions under test: int main(). File-scope objects or static assertions: size_t s; bool x.

## Control Flow
Defines 1 function(s): main. Notable operations in the exercised path: __atomic builtins, free.

## Dependencies
Headers included: <stddef.h>, <stdbool.h>. Compiler-specific dependencies: C11/GCC atomic builtins.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-warning, dg-error. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Memory-lifetime modeling is central here, so analyzer or sanitizer changes can easily flip the expected result. Atomic builtin tests are sensitive to memory-order handling and backend lowering details across targets. The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-require-effective-target sync_int_long } */. Signal summary: warnings=12, errors=1, bogus-checks=0, messages=0, final-scans=0, target-requirements=1, option-blocks=0, skip-rules=0.
