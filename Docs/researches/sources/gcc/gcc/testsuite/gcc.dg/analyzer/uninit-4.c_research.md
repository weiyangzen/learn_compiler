# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/uninit-4.c

## Purpose
Example of interprocedural detection of an uninitialized field in a heap-allocated struct. It primarily checks analyzer diagnostics or symbolic-state handling on a small, targeted C fragment. The scenario is decomposed across 3 helper/test functions.

## Important APIs/Data Structures
Functions under test: struct foo *__attribute__((noinline)) alloc_foo (int a, int b); void test_access_inited_fields(int x, int y, int z); void test_stop_after_accessing_uninit(int x, int y, int z). Named structs/unions/enums referenced: struct foo.

## Control Flow
Defines 3 function(s): __attribute__, test_access_inited_fields, test_stop_after_accessing_uninit. Observable branching/iteration constructs: if x3, return x4. Notable operations in the exercised path: malloc, free.

## Dependencies
Headers included: <stdlib.h>, "analyzer-decls.h". Compiler-specific dependencies: GNU attributes.

## Integration Points
Expected diagnostics are embedded inline through DejaGnu markers: dg-warning, dg-bogus, dg-message. Integration is with the analyzer regression suite, so state transitions such as allocation, frees, unknown calls, and taint matter more than final machine code.

## Risks
Memory-lifetime modeling is central here, so analyzer or sanitizer changes can easily flip the expected result. Attribute propagation and special-case semantic rules can change independently of surrounding syntax, producing unexpected behavior shifts. The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Signal summary: warnings=4, errors=0, bogus-checks=1, messages=1, final-scans=0, target-requirements=0, option-blocks=0, skip-rules=0.
