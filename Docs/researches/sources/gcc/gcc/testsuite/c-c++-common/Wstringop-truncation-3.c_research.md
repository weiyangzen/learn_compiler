# Research: sources/gcc/gcc/testsuite/c-c++-common/Wstringop-truncation-3.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wstringop-truncation. It uses the Wstringop-truncation-3 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR tree-optimization/84228.

## Important APIs/data structures
- Function definitions under test: foo.
- Declared helper/prototype surface: strncpy.
- Struct data carriers: S.

## Control flow
Top-level executable coverage comes from foo. Control constructs exercised include 1 if, 1 goto, 1 return.

## Dependencies
Declared external or forward APIs: strncpy. Library-facing calls under test: strncpy.

## Integration points
DejaGnu action: compile. Primary harness options: -Wstringop-truncation -O2 -g. The integration contract is the inline `dg-*` expectations in Wstringop-truncation-3.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Optimization is part of the stimulus, so early folding or inlining changes can shift whether the warning fires. Warnings depend on middle-end object-size, alias, or builtin modeling, making them sensitive to analysis improvements and regressions.

## Test/build signals
Build/test signals are entirely declarative: 22 source lines, 1 dg-do markers, 1 dg-options markers, 1 dg-bogus markers.
