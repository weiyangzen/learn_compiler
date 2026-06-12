# Research: sources/gcc/gcc/testsuite/c-c++-common/Wlogical-not-parentheses-1.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wlogical-not-parentheses. It uses the Wlogical-not-parentheses-1 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c/77292.

## Important APIs/data structures
- Function definitions under test: foo.

## Control flow
Top-level executable coverage comes from foo. Control constructs exercised include 1 if, 1 return.

## Dependencies
The case is mostly self-contained and depends on the testsuite harness plus the front end's built-in parsing and constant-folding rules.

## Integration points
DejaGnu action: compile. Primary harness options: -Wlogical-not-parentheses. The integration contract is the inline `dg-*` expectations in Wlogical-not-parentheses-1.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 26 source lines, 1 dg-do markers, 1 dg-options markers, 3 dg-warning markers.
