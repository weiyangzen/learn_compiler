# Research: sources/gcc/gcc/testsuite/c-c++-common/Wstringop-overflow.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wno-stringop-truncation, -Wstringop-overflow. It uses the Wstringop-overflow scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR middle-end/81117 - Improve buffer overflow checking in strncpy.

## Important APIs/data structures
- Function definitions under test: test_strncat, test_strncpy.
- Declared helper/prototype surface: strlen, strncat, strncpy, sink, T.
- Preprocessor fixtures: T.

## Control flow
Top-level executable coverage comes from test_strncat, test_strncpy. Control constructs exercised include 2 if, 1 for.

## Dependencies
Declared external or forward APIs: strlen, strncat, strncpy, sink, T. Library-facing calls under test: strncpy, strncat, strlen.

## Integration points
DejaGnu action: compile. Primary harness options: -O2 -Wstringop-overflow -Wno-stringop-truncation -ftrack-macro-expansion=0. The integration contract is the inline `dg-*` expectations in Wstringop-overflow.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Some expectations are marked `xfail`, so behavior is known to vary across targets or optimization pipelines. Optimization is part of the stimulus, so early folding or inlining changes can shift whether the warning fires. The case spans both C and C++ parsing modes, which raises the chance of language-version-specific drift. Warnings depend on middle-end object-size, alias, or builtin modeling, making them sensitive to analysis improvements and regressions.

## Test/build signals
Build/test signals are entirely declarative: 158 source lines, 1 dg-do markers, 1 dg-options markers, 10 dg-warning markers, 11 dg-message markers.
