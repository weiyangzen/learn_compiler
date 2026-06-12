# Research: sources/gcc/gcc/testsuite/c-c++-common/Wshift-negative-value-8.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wshift-negative-value. It uses the Wshift-negative-value-8 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c/65179.

## Important APIs/data structures
- The file intentionally stays minimal and uses only implicit scalar declarations and the testsuite directives to trigger the target warning.

## Control flow
The file has no substantive function body and instead relies on declarations, initializers, or directives to trigger diagnostics. Most coverage is expressed through static initializers, declarations, or single expressions instead of deeper statement flow.

## Dependencies
Direct includes: "Wshift-negative-value-1.c".

## Integration points
DejaGnu action: compile. Primary harness options: -O -Wshift-negative-value -fwrapv. The integration contract is the inline `dg-*` expectations in Wshift-negative-value-8.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 5 source lines, 1 dg-do markers, 1 dg-options markers.
