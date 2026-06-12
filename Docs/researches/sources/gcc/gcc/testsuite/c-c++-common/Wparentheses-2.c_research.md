# Research: sources/gcc/gcc/testsuite/c-c++-common/Wparentheses-2.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wparentheses. It uses the Wparentheses-2 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- Function definitions under test: f.
- Preprocessor fixtures: bool, true, false.

## Control flow
Top-level executable coverage comes from f. Control constructs exercised include 1 if.

## Dependencies
The case is mostly self-contained and depends on the testsuite harness plus the front end's built-in parsing and constant-folding rules.

## Integration points
DejaGnu action: compile. Primary harness options: -Wparentheses. The integration contract is the inline `dg-*` expectations in Wparentheses-2.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The case spans both C and C++ parsing modes, which raises the chance of language-version-specific drift.

## Test/build signals
Build/test signals are entirely declarative: 18 source lines, 1 dg-do markers, 1 dg-options markers, 1 dg-bogus markers.
