# Research: sources/gcc/gcc/testsuite/gcc.dg/asan/use-after-scope-5.c

## Purpose
This file is a GCC AddressSanitizer testsuite case named `use-after-scope-5`. It primarily checks sanitizer instrumentation, stack poisoning behavior, or emitted sanitizer helpers. The scenario is decomposed across 2 helper/test functions.

## Important APIs/Data Structures
Functions under test: __attribute__((always_inline)) inline static void foo(int v); int main(int argc, char **argv). File-scope objects or static assertions: int *ptr.

## Control Flow
Defines 2 function(s): foo, main. Observable branching/iteration constructs: for x1, return x1.

## Dependencies
Compiler-specific dependencies: GNU attributes.

## Integration Points
Harness mode: run. Integration is with the ASan suite, so poisoning markers, sanitizer helper calls, or use-after-scope instrumentation are first-class expectations.

## Risks
Attribute propagation and special-case semantic rules can change independently of surrounding syntax, producing unexpected behavior shifts.

## Test/Build Signals
Relevant directives/comments: // { dg-do run } | // { dg-shouldfail "asan" } | // { dg-output "ERROR: AddressSanitizer: stack-use-after-scope on address.*(\n|\r\n|\r)" } | // { dg-output "READ of size 4 at.*" } | // { dg-output ".*'values' \\(line 10\\) <== Memory access at offset \[0-9\]* is inside this variable.*" }. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=0, skip-rules=0.
