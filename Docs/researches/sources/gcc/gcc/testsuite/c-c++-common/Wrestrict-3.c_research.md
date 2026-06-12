# Research: sources/gcc/gcc/testsuite/c-c++-common/Wrestrict-3.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wrestrict. It uses the Wrestrict-3 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c/83989.

## Important APIs/data structures
- Function definitions under test: foo, bar.
- Declared helper/prototype surface: __attribute__, baz, __builtin_free, __builtin_memcpy.
- Preprocessor fixtures: SIZE.
- Attribute spellings exercised: __malloc__.

## Control flow
Top-level executable coverage comes from foo, bar. Control constructs exercised include 2 if, 2 while, 2 return.

## Dependencies
Declared external or forward APIs: __attribute__, baz, __builtin_free, __builtin_memcpy. Compiler builtins referenced: __builtin_malloc, __builtin_free, __builtin_memcpy.

## Integration points
DejaGnu action: compile. Primary harness options: -O2 -Wrestrict. The integration contract is the inline `dg-*` expectations in Wrestrict-3.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Optimization is part of the stimulus, so early folding or inlining changes can shift whether the warning fires. Attribute parsing is central here, so namespace spelling, ignored-attribute policy, or inline attribute semantics can change the expected diagnostics. Warnings depend on middle-end object-size, alias, or builtin modeling, making them sensitive to analysis improvements and regressions.

## Test/build signals
Build/test signals are entirely declarative: 48 source lines, 1 dg-do markers, 1 dg-options markers, 2 dg-bogus markers.
