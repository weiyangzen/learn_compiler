# Research: sources/gcc/gcc/testsuite/c-c++-common/Wsequence-point-2.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wall. It uses the Wsequence-point-2 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c/69661 - missing -Wsequence-point warning.

## Important APIs/data structures
- Function definitions under test: fn1, fn2.
- Declared helper/prototype surface: fn1.

## Control flow
Top-level executable coverage comes from fn1, fn2. Most coverage is expressed through static initializers, declarations, or single expressions instead of deeper statement flow.

## Dependencies
Declared external or forward APIs: fn1.

## Integration points
DejaGnu action: compile. Primary harness options: -Wall. The integration contract is the inline `dg-*` expectations in Wsequence-point-2.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 13 source lines, 1 dg-do markers, 1 dg-options markers, 1 dg-warning markers.
