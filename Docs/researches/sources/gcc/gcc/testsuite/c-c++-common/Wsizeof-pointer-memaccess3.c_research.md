# Research: sources/gcc/gcc/testsuite/c-c++-common/Wsizeof-pointer-memaccess3.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wno-stringop-overflow, -Wno-stringop-truncation, -Wsizeof-pointer-memaccess. It uses the Wsizeof-pointer-memaccess3 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- Function definitions under test: test_string_literal, test_char_array, test_char_array_chk, test_string_literal_chk.
- Declared helper/prototype surface: sink, memcpy, mempcpy, memmove, memset, stpncpy, and 2 more.
- Preprocessor fixtures: bos, bos0, memset, memcpy, memmove, mempcpy, and 5 more.

## Control flow
Top-level executable coverage comes from test_string_literal, test_char_array, test_char_array_chk, test_string_literal_chk. Control constructs exercised include 1 for.

## Dependencies
Declared external or forward APIs: sink, memcpy, mempcpy, memmove, memset, stpncpy, and 2 more. Library-facing calls under test: memcpy, memmove, mempcpy, memset, strncpy, strncat. Compiler builtins referenced: __builtin_object_size, __builtin___.

## Integration points
DejaGnu action: compile. Primary harness options: -Wsizeof-pointer-memaccess -Wno-stringop-overflow -Wno-stringop-truncation -ftrack-macro-expansion=0. The integration contract is the inline `dg-*` expectations in Wsizeof-pointer-memaccess3.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Some expectations are marked `xfail`, so behavior is known to vary across targets or optimization pipelines. Warnings depend on middle-end object-size, alias, or builtin modeling, making them sensitive to analysis improvements and regressions.

## Test/build signals
Build/test signals are entirely declarative: 132 source lines, 1 dg-do markers, 1 dg-options markers, 24 dg-warning markers.
