# Research: sources/gcc/gcc/testsuite/c-c++-common/Winit-self2.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Winit-self, -Wuninitialized. It uses the Winit-self2 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR middle-end/102633.

## Important APIs/data structures
- Function definitions under test: fn1, fn2, fn3, fn4.

## Control flow
Top-level executable coverage comes from fn1, fn2, fn3, fn4. Control constructs exercised include 4 return.

## Dependencies
The case is mostly self-contained and depends on the testsuite harness plus the front end's built-in parsing and constant-folding rules.

## Integration points
DejaGnu action: compile. Primary harness options: -Wuninitialized -Winit-self. The integration contract is the inline `dg-*` expectations in Winit-self2.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 31 source lines, 1 dg-do markers, 1 dg-options markers, 4 dg-warning markers.
