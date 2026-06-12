# Research: sources/gcc/gcc/testsuite/c-c++-common/Wsizeof-pointer-memaccess4.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wall, -Wsizeof-pointer-memaccess. It uses the Wsizeof-pointer-memaccess4 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR c/88065 - ICE in -Wsizeof-pointer-memaccess on an invalid strncpy.

## Important APIs/data structures
- Function definitions under test: test_invalid_dst, test_invalid_src, test_invalid_bound, test_cxx_invalid_dst.
- Declared helper/prototype surface: strncpy, __builtin_strncpy.
- Struct data carriers: A, B.

## Control flow
Top-level executable coverage comes from test_invalid_dst, test_invalid_src, test_invalid_bound, test_cxx_invalid_dst. Control constructs exercised include 1 for.

## Dependencies
Declared external or forward APIs: strncpy, __builtin_strncpy. Library-facing calls under test: strncpy. Compiler builtins referenced: __builtin_strncpy.

## Integration points
DejaGnu action: compile. Primary harness options: -Wall -Wsizeof-pointer-memaccess. The integration contract is the inline `dg-*` expectations in Wsizeof-pointer-memaccess4.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Warnings depend on middle-end object-size, alias, or builtin modeling, making them sensitive to analysis improvements and regressions.

## Test/build signals
Build/test signals are entirely declarative: 36 source lines, 1 dg-do markers, 1 dg-options markers, 4 dg-error markers.
