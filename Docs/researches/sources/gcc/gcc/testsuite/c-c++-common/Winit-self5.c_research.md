# Research: sources/gcc/gcc/testsuite/c-c++-common/Winit-self5.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wall, -Wno-init-self. It uses the Winit-self5 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c++/105593.

## Important APIs/data structures
- Function definitions under test: baz, foo, qux, corge.
- Declared helper/prototype surface: bar.

## Control flow
Top-level executable coverage comes from baz, foo, qux, corge. Control constructs exercised include 2 return.

## Dependencies
Declared external or forward APIs: bar.

## Integration points
DejaGnu action: compile. Primary harness options: -W -Wall -Wno-init-self. The integration contract is the inline `dg-*` expectations in Winit-self5.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 36 source lines, 1 dg-do markers, 1 dg-options markers, 2 dg-bogus markers.
