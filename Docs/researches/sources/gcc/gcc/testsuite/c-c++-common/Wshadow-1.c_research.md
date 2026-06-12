# Research: sources/gcc/gcc/testsuite/c-c++-common/Wshadow-1.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wno-shadow, -Wshadow. It uses the Wshadow-1 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- The file intentionally stays minimal and uses only implicit scalar declarations and the testsuite directives to trigger the target warning.

## Control flow
The file has no substantive function body and instead relies on declarations, initializers, or directives to trigger diagnostics. Most coverage is expressed through static initializers, declarations, or single expressions instead of deeper statement flow.

## Dependencies
The case is mostly self-contained and depends on the testsuite harness plus the front end's built-in parsing and constant-folding rules.

## Integration points
DejaGnu action: compile. Additional harness options: -Wshadow=local -Wno-shadow=compatible-local. The integration contract is the inline `dg-*` expectations in Wshadow-1.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 24 source lines, 1 dg-do markers, 1 dg-additional-options markers, 4 dg-warning markers, 2 dg-bogus markers.
