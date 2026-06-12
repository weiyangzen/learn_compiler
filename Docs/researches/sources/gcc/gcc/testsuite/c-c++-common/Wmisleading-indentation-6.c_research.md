# Research: sources/gcc/gcc/testsuite/c-c++-common/Wmisleading-indentation-6.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wmisleading-indentation. It uses the Wmisleading-indentation-6 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c++/71637.

## Important APIs/data structures
- Function definitions under test: main.
- Declared helper/prototype surface: m.
- Preprocessor fixtures: m.

## Control flow
Top-level executable coverage comes from main. Control constructs exercised include 1 if, 1 return.

## Dependencies
Declared external or forward APIs: m.

## Integration points
Primary harness options: -ftrack-macro-expansion=0 -Wmisleading-indentation. The integration contract is the inline `dg-*` expectations in Wmisleading-indentation-6.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 11 source lines, 1 dg-options markers.
