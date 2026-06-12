# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/unknown-fns.c

## Purpose
Verify that the analyzer correctly purges state when it sees a call to an unknown function. It primarily checks analyzer diagnostics or symbolic-state handling on a small, targeted C fragment. The scenario is decomposed across 9 helper/test functions.

## Important APIs/Data Structures
Functions under test: void test_1(krb5_data inbuf); void test_1a(krb5_data inbuf); void test_2(void); void test_3a(void); void test_3b(void); void test_4a(void); .... Named structs/unions/enums referenced: struct _krb5_data, struct foo. External interfaces referenced: extern void krb5_read_message(krb5_data *buf); extern void unknown_side_effects (void).

## Control Flow
Defines 9 function(s): test_1, test_1a, test_2, test_3a, test_3b, test_4a, test_4b, test_5, plus 1 more. Notable operations in the exercised path: malloc, free.

## Dependencies
Headers included: <stdlib.h>. Compiler-specific dependencies: GNU attributes. Some behavior is delegated to external declarations supplied by libc, auxiliary test objects, or target runtime hooks.

## Integration Points
Expected diagnostics are embedded inline through DejaGnu markers: dg-warning, dg-bogus. Integration is with the analyzer regression suite, so state transitions such as allocation, frees, unknown calls, and taint matter more than final machine code.

## Risks
Memory-lifetime modeling is central here, so analyzer or sanitizer changes can easily flip the expected result. Attribute propagation and special-case semantic rules can change independently of surrounding syntax, producing unexpected behavior shifts. The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Signal summary: warnings=3, errors=0, bogus-checks=6, messages=0, final-scans=0, target-requirements=0, option-blocks=0, skip-rules=0.
