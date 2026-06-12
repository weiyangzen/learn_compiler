# Research: sources/gcc/gcc/testsuite/c-c++-common/Wmisleading-indentation-3.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wmisleading-indentation. It uses the Wmisleading-indentation-3 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- Function definitions under test: fn_5, fn_6, fn_14.
- Declared helper/prototype surface: foo, bar.
- Preprocessor fixtures: FOR_EACH.

## Control flow
Top-level executable coverage comes from fn_5, fn_6, fn_14. Control constructs exercised include 9 if, 8 for, 6 goto, 1 return.

## Dependencies
Declared external or forward APIs: foo, bar.

## Integration points
DejaGnu action: compile. Primary harness options: -Wmisleading-indentation -fdiagnostics-show-caret. The integration contract is the inline `dg-*` expectations in Wmisleading-indentation-3.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 82 source lines, 1 dg-do markers, 1 dg-options markers, 2 dg-warning markers, 5 dg-message markers.
