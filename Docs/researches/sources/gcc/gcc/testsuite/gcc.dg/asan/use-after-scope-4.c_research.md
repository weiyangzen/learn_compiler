# Research: sources/gcc/gcc/testsuite/gcc.dg/asan/use-after-scope-4.c

## Purpose
This file is a GCC AddressSanitizer testsuite case named `use-after-scope-4`. It primarily checks sanitizer instrumentation, stack poisoning behavior, or emitted sanitizer helpers. The scenario is driven mainly through `__attribute__`.

## Important APIs/Data Structures
Functions under test: void __attribute__((no_sanitize(("address")))) __attribute__((no_sanitize(("undefined")))) __attribute__((no_sanitize(("address")))) __attribute__((no_sanitize(("null")))) FN (fn1) void __attribute__((no_sanitize(("all")))) FN (fn2) void __attribute__((no_sanitize_address)) FN (fn3) int main (void).

## Control Flow
Defines 1 function(s): __attribute__. Observable branching/iteration constructs: return x1.

## Dependencies
Compiler-specific dependencies: GCC builtins, GNU attributes.

## Integration Points
Harness mode: run. Integration is with the ASan suite, so poisoning markers, sanitizer helper calls, or use-after-scope instrumentation are first-class expectations.

## Risks
Attribute propagation and special-case semantic rules can change independently of surrounding syntax, producing unexpected behavior shifts.

## Test/Build Signals
Relevant directives/comments: // { dg-do run } | /* { dg-options "-fno-stack-protector" } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
