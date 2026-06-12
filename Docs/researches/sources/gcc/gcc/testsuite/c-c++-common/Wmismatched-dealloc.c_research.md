# Research: sources/gcc/gcc/testsuite/c-c++-common/Wmismatched-dealloc.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wall. It uses the Wmismatched-dealloc scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR middle-end/98166: bogus -Wmismatched-dealloc on user-defined allocator.

## Important APIs/data structures
- Function definitions under test: dealloc_shrt, test_nowarn_shrt, alloc_int, test_nowarn_int, alloc_long, test_nowarn_long, and 1 more.
- Declared helper/prototype surface: __builtin_free, dealloc_shrt, dealloc_int, dealloc_long, __attribute__, dealloc_float.
- Attribute spellings exercised: malloc (dealloc_shrt, malloc (dealloc_int, 1, malloc (dealloc_long, 2, malloc (dealloc_float, 3.

## Control flow
Top-level executable coverage comes from dealloc_shrt, test_nowarn_shrt, alloc_int, test_nowarn_int, alloc_long, test_nowarn_long, and 1 more. Control constructs exercised include 3 return.

## Dependencies
Declared external or forward APIs: __builtin_free, dealloc_shrt, dealloc_int, dealloc_long, __attribute__, dealloc_float. Library-facing calls under test: malloc, free. Compiler builtins referenced: __builtin_free, __builtin_malloc.

## Integration points
DejaGnu action: compile. Primary harness options: -O2 -Wall. The integration contract is the inline `dg-*` expectations in Wmismatched-dealloc.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Optimization is part of the stimulus, so early folding or inlining changes can shift whether the warning fires. Attribute parsing is central here, so namespace spelling, ignored-attribute policy, or inline attribute semantics can change the expected diagnostics. Warnings depend on middle-end object-size, alias, or builtin modeling, making them sensitive to analysis improvements and regressions.

## Test/build signals
Build/test signals are entirely declarative: 67 source lines, 1 dg-do markers, 1 dg-options markers, 2 dg-warning markers, 1 dg-message markers, 4 dg-bogus markers.
