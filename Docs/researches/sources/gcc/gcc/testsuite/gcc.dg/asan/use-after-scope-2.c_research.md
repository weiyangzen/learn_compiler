# Research: sources/gcc/gcc/testsuite/gcc.dg/asan/use-after-scope-2.c

## Purpose
This file is a GCC AddressSanitizer testsuite case named `use-after-scope-2`. It primarily checks sanitizer instrumentation, stack poisoning behavior, or emitted sanitizer helpers. The scenario is decomposed across 3 helper/test functions.

## Important APIs/Data Structures
Functions under test: int *bar(int *x, int *y); int foo(void); int main(void).

## Control Flow
Defines 3 function(s): bar, foo, main. Observable branching/iteration constructs: if x1, return x4.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Harness mode: run. Integration is with the ASan suite, so poisoning markers, sanitizer helper calls, or use-after-scope instrumentation are first-class expectations.

## Risks
The main risk is silent drift between the language rule under test and the encoded harness expectation.

## Test/Build Signals
Relevant directives/comments: // { dg-do run } | // { dg-shouldfail "asan" } | // { dg-output "ERROR: AddressSanitizer: stack-use-after-scope on address.*(\n|\r\n|\r)" } | // { dg-output "READ of size 4 at.*" } | // { dg-output ".*'c' \\(line 37\\) <== Memory access at offset \[0-9\]* is inside this variable.*" }. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=0, skip-rules=0.
