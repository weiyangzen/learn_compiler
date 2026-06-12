# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic-fetch-bool.c

## Purpose
PR c/68966 - atomic_fetch_* on atomic_bool not diagnosed Test to verify that calls to __atomic_fetch_op funcions with a _Bool argument are rejected. This is necessary because GCC expects that all initialized _Bool objects have a specific representation and allowing atomic operations to change it would break the invariant. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is decomposed across 2 helper/test functions.

## Important APIs/Data Structures
Functions under test: void test_atomic_bool(_Atomic _Bool *a); void test_bool(_Bool *b).

## Control Flow
Defines 2 function(s): test_atomic_bool, test_bool. Notable operations in the exercised path: __atomic builtins.

## Dependencies
Compiler-specific dependencies: C11/GCC atomic builtins.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-error. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Atomic builtin tests are sensitive to memory-order handling and backend lowering details across targets. The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* PR c/68966 - atomic_fetch_* on atomic_bool not diagnosed | /* { dg-do compile } */ | /* { dg-options "-pedantic-errors -std=c11" } */. Signal summary: warnings=0, errors=24, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
