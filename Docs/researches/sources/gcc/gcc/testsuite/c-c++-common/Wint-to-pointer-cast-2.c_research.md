# Research: sources/gcc/gcc/testsuite/c-c++-common/Wint-to-pointer-cast-2.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wint-to-pointer-cast. It uses the Wint-to-pointer-cast-2 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- Function definitions under test: f.

## Control flow
Top-level executable coverage comes from f. Control constructs exercised include 1 return.

## Dependencies
The case is mostly self-contained and depends on the testsuite harness plus the front end's built-in parsing and constant-folding rules.

## Integration points
DejaGnu action: compile. Primary harness options: -Wint-to-pointer-cast. The integration contract is the inline `dg-*` expectations in Wint-to-pointer-cast-2.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 12 source lines, 1 dg-do markers, 1 dg-options markers, 1 dg-warning markers.
