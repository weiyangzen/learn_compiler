# Research: sources/gcc/gcc/testsuite/c-c++-common/Wmultistatement-macros-1.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wmultistatement-macros. It uses the Wmultistatement-macros-1 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c/80116.

## Important APIs/data structures
- Function definitions under test: fn1, fn2, fn3, fn4, fn5, fn6, and 6 more.
- Declared helper/prototype surface: SWAP, SET.
- Preprocessor fixtures: SWAP, STUFF, STUFF2, STUFF3, SET, STUFF4, and 2 more.

## Control flow
Top-level executable coverage comes from fn1, fn2, fn3, fn4, fn5, fn6, and 6 more. Control constructs exercised include 14 if, 1 goto.

## Dependencies
Declared external or forward APIs: SWAP, SET.

## Integration points
DejaGnu action: compile. Primary harness options: -Wmultistatement-macros. The integration contract is the inline `dg-*` expectations in Wmultistatement-macros-1.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 118 source lines, 1 dg-do markers, 1 dg-options markers, 1 dg-warning markers, 7 dg-message markers.
