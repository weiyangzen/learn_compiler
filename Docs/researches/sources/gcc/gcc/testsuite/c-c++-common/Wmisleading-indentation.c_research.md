# Research: sources/gcc/gcc/testsuite/c-c++-common/Wmisleading-indentation.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wall, -Wmisleading-indentation. It uses the Wmisleading-indentation scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- Function definitions under test: fn_1, fn_2, fn_3, fn_4, fn_5, fn_6, and 66 more.
- Declared helper/prototype surface: foo, bar, DLSYM_OPT, GET_UNSIGNED_NUMBER, FOR_EACH, statements.
- Preprocessor fixtures: FOR_EACH, DLSYM, DLSYM_OPT, GET_UNSIGNED_NUMBER, EMPTY, emit, and 2 more.

## Control flow
Top-level executable coverage comes from fn_1, fn_2, fn_3, fn_4, fn_5, fn_6, and 66 more. Control constructs exercised include 215 if, 65 for, 36 while, 8 goto, 22 return.

## Dependencies
Declared external or forward APIs: foo, bar, DLSYM_OPT, GET_UNSIGNED_NUMBER, FOR_EACH, statements.

## Integration points
DejaGnu action: compile. Primary harness options: -Wmisleading-indentation -Wall. The integration contract is the inline `dg-*` expectations in Wmisleading-indentation.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 1240 source lines, 1 dg-do markers, 1 dg-options markers, 36 dg-warning markers, 65 dg-message markers.
