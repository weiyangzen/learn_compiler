# Research: sources/gcc/gcc/testsuite/c-c++-common/Wmisleading-indentation-5.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wmisleading-indentation. It uses the Wmisleading-indentation-5 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c/80076.

## Important APIs/data structures
- Function definitions under test: test01, test02, test03, test04, test05.
- Declared helper/prototype surface: foo, bar, baz, wrapper.
- Preprocessor fixtures: bar, baz, wrapper.

## Control flow
Top-level executable coverage comes from test01, test02, test03, test04, test05. Control constructs exercised include 5 if.

## Dependencies
Declared external or forward APIs: foo, bar, baz, wrapper.

## Integration points
Primary harness options: -Wmisleading-indentation. Target or language gating appears in *-*-*. The integration contract is the inline `dg-*` expectations in Wmisleading-indentation-5.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 56 source lines, 1 dg-options markers, 5 dg-warning markers, 7 dg-message markers.
