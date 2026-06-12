# Research: sources/gcc/gcc/testsuite/c-c++-common/Wstringop-truncation-4.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wall, -Wstringop-truncation. It uses the Wstringop-truncation-4 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR middle-end/84725 - enable attribute nonstring for all narrow character.

## Important APIs/data structures
- Function definitions under test: test_arrays, test_pointers, test_const_arrays, test_const_pointers, test_volatile_arrays, test_volatile_pointers, and 2 more.
- Declared helper/prototype surface: strncpy.
- Preprocessor fixtures: S.
- Struct data carriers: Arrays, Pointers, ConstArrays, ConstPointers, VolatileArrays, VolatilePointers, and 2 more.

## Control flow
Top-level executable coverage comes from test_arrays, test_pointers, test_const_arrays, test_const_pointers, test_volatile_arrays, test_volatile_pointers, and 2 more. Control constructs exercised include 1 if, 2 for.

## Dependencies
Declared external or forward APIs: strncpy. Library-facing calls under test: strncpy.

## Integration points
DejaGnu action: compile. Primary harness options: -O2 -Wall -Wstringop-truncation -fno-ipa-icf. The integration contract is the inline `dg-*` expectations in Wstringop-truncation-4.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Optimization is part of the stimulus, so early folding or inlining changes can shift whether the warning fires. The case spans both C and C++ parsing modes, which raises the chance of language-version-specific drift. Warnings depend on middle-end object-size, alias, or builtin modeling, making them sensitive to analysis improvements and regressions.

## Test/build signals
Build/test signals are entirely declarative: 137 source lines, 1 dg-do markers, 1 dg-options markers, 24 dg-warning markers, 1 dg-prune-output markers.
