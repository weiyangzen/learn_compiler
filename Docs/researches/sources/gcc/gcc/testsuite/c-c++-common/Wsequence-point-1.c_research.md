# Research: sources/gcc/gcc/testsuite/c-c++-common/Wsequence-point-1.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wsequence-point. It uses the Wsequence-point-1 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c++/57274.

## Important APIs/data structures
- Function definitions under test: bar, baz.
- Declared helper/prototype surface: foo.

## Control flow
Top-level executable coverage comes from bar, baz. Most coverage is expressed through static initializers, declarations, or single expressions instead of deeper statement flow.

## Dependencies
Declared external or forward APIs: foo.

## Integration points
DejaGnu action: compile. Primary harness options: -Wsequence-point. The integration contract is the inline `dg-*` expectations in Wsequence-point-1.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 17 source lines, 1 dg-do markers, 1 dg-options markers, 2 dg-bogus markers.
