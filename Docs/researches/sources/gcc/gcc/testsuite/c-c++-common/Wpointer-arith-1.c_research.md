# Research: sources/gcc/gcc/testsuite/c-c++-common/Wpointer-arith-1.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wno-pointer-arith, -Wpedantic. It uses the Wpointer-arith-1 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- Function definitions under test: h.
- Declared helper/prototype surface: void, sizeof.

## Control flow
Top-level executable coverage comes from h. Most coverage is expressed through static initializers, declarations, or single expressions instead of deeper statement flow.

## Dependencies
Declared external or forward APIs: void, sizeof.

## Integration points
DejaGnu action: compile. Primary harness options: -Wpedantic -Wno-pointer-arith. The integration contract is the inline `dg-*` expectations in Wpointer-arith-1.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 26 source lines, 1 dg-do markers, 1 dg-options markers.
