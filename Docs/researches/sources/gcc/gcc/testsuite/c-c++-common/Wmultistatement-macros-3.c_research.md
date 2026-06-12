# Research: sources/gcc/gcc/testsuite/c-c++-common/Wmultistatement-macros-3.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wmultistatement-macros. It uses the Wmultistatement-macros-3 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c/80116.

## Important APIs/data structures
- Function definitions under test: fn.
- Declared helper/prototype surface: CHECK.
- Preprocessor fixtures: CHECK.

## Control flow
Top-level executable coverage comes from fn. Control constructs exercised include 1 if.

## Dependencies
Declared external or forward APIs: CHECK. Compiler builtins referenced: __builtin_abort.

## Integration points
DejaGnu action: compile. Primary harness options: -Wmultistatement-macros. The integration contract is the inline `dg-*` expectations in Wmultistatement-macros-3.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Warnings depend on middle-end object-size, alias, or builtin modeling, making them sensitive to analysis improvements and regressions.

## Test/build signals
Build/test signals are entirely declarative: 12 source lines, 1 dg-do markers, 1 dg-options markers.
