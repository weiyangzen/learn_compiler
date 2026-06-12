# Research: sources/gcc/gcc/testsuite/c-c++-common/Wmultistatement-macros-10.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wmultistatement-macros. It uses the Wmultistatement-macros-10 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c/80116.

## Important APIs/data structures
- Function definitions under test: fn0, fn1, fn2, fn3.
- Declared helper/prototype surface: SWAP.
- Preprocessor fixtures: SWAP, M1, M2, M3, M4, INC.

## Control flow
Top-level executable coverage comes from fn0, fn1, fn2, fn3. Control constructs exercised include 13 switch, 1 goto. There are 13 switch labels, which is relevant for fallthrough-oriented matching.

## Dependencies
Declared external or forward APIs: SWAP.

## Integration points
DejaGnu action: compile. Primary harness options: -Wmultistatement-macros. The integration contract is the inline `dg-*` expectations in Wmultistatement-macros-10.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The main risk is diagnostic churn: small parser or warning-heuristic changes can alter message wording or source location matching.

## Test/build signals
Build/test signals are entirely declarative: 82 source lines, 1 dg-do markers, 1 dg-options markers, 1 dg-warning markers, 10 dg-message markers.
