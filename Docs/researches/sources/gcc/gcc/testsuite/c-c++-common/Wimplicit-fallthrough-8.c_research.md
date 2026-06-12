# Research: sources/gcc/gcc/testsuite/c-c++-common/Wimplicit-fallthrough-8.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wimplicit-fallthrough. It uses the Wimplicit-fallthrough-8 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c/7652.

## Important APIs/data structures
- Function definitions under test: fn1, fn2, fn3, fn4, fn5, fn6.
- Declared helper/prototype surface: grace.

## Control flow
Top-level executable coverage comes from fn1, fn2, fn3, fn4, fn5, fn6. Control constructs exercised include 6 switch, 6 if, 8 goto. There are 10 switch labels, which is relevant for fallthrough-oriented matching.

## Dependencies
Declared external or forward APIs: grace.

## Integration points
DejaGnu action: compile. Primary harness options: -Wimplicit-fallthrough. The integration contract is the inline `dg-*` expectations in Wimplicit-fallthrough-8.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 101 source lines, 1 dg-do markers, 1 dg-options markers, 3 dg-warning markers.
