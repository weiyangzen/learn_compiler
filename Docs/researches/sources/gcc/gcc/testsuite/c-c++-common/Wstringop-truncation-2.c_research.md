# Research: sources/gcc/gcc/testsuite/c-c++-common/Wstringop-truncation-2.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wno-stringop-overflow, -Wstringop-truncation. It uses the Wstringop-truncation-2 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- Function definitions under test: stpncpy_arr_1, stpncpy_str_nowarn_1, stpncpy_str_nowarn_2, stpncpy_str_nowarn_3, stpncpy_str_nowarn_4, strncpy_arr_1, and 3 more.
- Declared helper/prototype surface: sink, stpncpy, strncpy.
- Preprocessor fixtures: stpncpy, strncpy.
- Struct data carriers: A, B, C.
- Attribute spellings exercised: nonstring.

## Control flow
Top-level executable coverage comes from stpncpy_arr_1, stpncpy_str_nowarn_1, stpncpy_str_nowarn_2, stpncpy_str_nowarn_3, stpncpy_str_nowarn_4, strncpy_arr_1, and 3 more. Most coverage is expressed through static initializers, declarations, or single expressions instead of deeper statement flow.

## Dependencies
Declared external or forward APIs: sink, stpncpy, strncpy. Library-facing calls under test: strncpy. Compiler builtins referenced: __builtin_stpncpy.

## Integration points
DejaGnu action: compile. Primary harness options: -O2 -Wstringop-truncation -Wno-stringop-overflow -ftrack-macro-expansion=0. The integration contract is the inline `dg-*` expectations in Wstringop-truncation-2.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Optimization is part of the stimulus, so early folding or inlining changes can shift whether the warning fires. Attribute parsing is central here, so namespace spelling, ignored-attribute policy, or inline attribute semantics can change the expected diagnostics. Warnings depend on middle-end object-size, alias, or builtin modeling, making them sensitive to analysis improvements and regressions.

## Test/build signals
Build/test signals are entirely declarative: 105 source lines, 1 dg-do markers, 1 dg-options markers, 2 dg-warning markers, 5 dg-bogus markers.
