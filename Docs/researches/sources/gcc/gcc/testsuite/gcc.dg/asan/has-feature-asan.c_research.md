# Research: sources/gcc/gcc/testsuite/gcc.dg/asan/has-feature-asan.c

## Purpose
This file is a GCC AddressSanitizer testsuite case named `has-feature-asan`. It primarily checks sanitizer instrumentation, stack poisoning behavior, or emitted sanitizer helpers. The test is mostly declaration-driven and relies on compile-time constraints rather than a runtime path.

## Important APIs/Data Structures
The visible API surface is minimal: the harness directives and a compact test entrypoint are the main contract in this file.

## Control Flow
Observable branching/iteration constructs: if x1.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Harness mode: compile. Integration is with the ASan suite, so poisoning markers, sanitizer helper calls, or use-after-scope instrumentation are first-class expectations.

## Risks
The main risk is silent drift between the language rule under test and the encoded harness expectation.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "-fsanitize=address" } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
