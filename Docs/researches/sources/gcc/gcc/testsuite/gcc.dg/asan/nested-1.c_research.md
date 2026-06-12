# Research: sources/gcc/gcc/testsuite/gcc.dg/asan/nested-1.c

## Purpose
This file is a GCC AddressSanitizer testsuite case named `nested-1`. It primarily checks sanitizer instrumentation, stack poisoning behavior, or emitted sanitizer helpers. The scenario is decomposed across 2 helper/test functions.

## Important APIs/Data Structures
Functions under test: int f(int i); auto int g().

## Control Flow
Defines 2 function(s): f, g. Observable branching/iteration constructs: return x3.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Harness mode: compile. Integration is with the ASan suite, so poisoning markers, sanitizer helper calls, or use-after-scope instrumentation are first-class expectations.

## Risks
The main risk is silent drift between the language rule under test and the encoded harness expectation.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "-fsanitize=address" } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
