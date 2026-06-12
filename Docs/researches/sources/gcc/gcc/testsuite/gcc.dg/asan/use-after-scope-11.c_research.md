# Research: sources/gcc/gcc/testsuite/gcc.dg/asan/use-after-scope-11.c

## Purpose
This file is a GCC AddressSanitizer testsuite case named `use-after-scope-11`. It primarily checks sanitizer instrumentation, stack poisoning behavior, or emitted sanitizer helpers. The scenario is decomposed across 2 helper/test functions.

## Important APIs/Data Structures
Functions under test: void get(char **x); int main(). File-scope objects or static assertions: char ptr[] = "sparta2".

## Control Flow
Defines 2 function(s): get, main. Observable branching/iteration constructs: if x3, for x1, goto x1, return x1. Notable operations in the exercised path: abort.

## Dependencies
Headers included: <string.h>. Compiler-specific dependencies: GCC builtins.

## Integration Points
Harness mode: run. Integration is with the ASan suite, so poisoning markers, sanitizer helper calls, or use-after-scope instrumentation are first-class expectations.

## Risks
The main risk is silent drift between the language rule under test and the encoded harness expectation.

## Test/Build Signals
Relevant directives/comments: // { dg-do run }. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=0, skip-rules=0. Runtime mismatches are converted into hard failures via `abort()`.
