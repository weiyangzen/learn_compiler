# Research: sources/gcc/gcc/testsuite/c-c++-common/Wmisleading-indentation-4.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wmisleading-indentation. It uses the Wmisleading-indentation-4 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c++/70639.

## Important APIs/data structures
- Function definitions under test: foo.
- Declared helper/prototype surface: bar.

## Control flow
Top-level executable coverage comes from foo. Control constructs exercised include 1 switch.

## Dependencies
Declared external or forward APIs: bar.

## Integration points
DejaGnu action: compile. Primary harness options: -Wmisleading-indentation. The integration contract is the inline `dg-*` expectations in Wmisleading-indentation-4.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 11 source lines, 1 dg-do markers, 1 dg-options markers.
