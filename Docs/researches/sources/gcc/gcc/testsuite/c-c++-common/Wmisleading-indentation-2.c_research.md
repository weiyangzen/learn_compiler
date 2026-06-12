# Research: sources/gcc/gcc/testsuite/c-c++-common/Wmisleading-indentation-2.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wmisleading-indentation. It uses the Wmisleading-indentation-2 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- Function definitions under test: fn.

## Control flow
Top-level executable coverage comes from fn. Control constructs exercised include 1 switch, 5 if, 1 for, 8 return. There are 2 switch labels, which is relevant for fallthrough-oriented matching.

## Dependencies
The case is mostly self-contained and depends on the testsuite harness plus the front end's built-in parsing and constant-folding rules.

## Integration points
DejaGnu action: compile. Primary harness options: -Wmisleading-indentation. The integration contract is the inline `dg-*` expectations in Wmisleading-indentation-2.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 56 source lines, 1 dg-do markers, 1 dg-options markers.
