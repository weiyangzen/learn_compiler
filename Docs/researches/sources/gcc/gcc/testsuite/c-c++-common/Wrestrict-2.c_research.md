# Research: sources/gcc/gcc/testsuite/c-c++-common/Wrestrict-2.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wrestrict. It uses the Wrestrict-2 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR 35503 - Warn about restricted pointers.

## Important APIs/data structures
- Function definitions under test: wrap_memcpy, call_memcpy, wrap_strcat, call_strcat, wrap_strcpy, call_strcpy, and 4 more.
- Declared helper/prototype surface: memcpy, strcat, strcpy, strncat, strncpy, wrap_memcpy, and 4 more.

## Control flow
Top-level executable coverage comes from wrap_memcpy, call_memcpy, wrap_strcat, call_strcat, wrap_strcpy, call_strcpy, and 4 more. Control constructs exercised include 2 if, 2 for.

## Dependencies
Direct includes: <stddef.h>, <string.h>. Declared external or forward APIs: memcpy, strcat, strcpy, strncat, strncpy, wrap_memcpy, and 4 more. Library-facing calls under test: memcpy, strcpy, strncpy, strncat, strcat.

## Integration points
DejaGnu action: compile. Primary harness options: -O2 -Wrestrict. The integration contract is the inline `dg-*` expectations in Wrestrict-2.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Optimization is part of the stimulus, so early folding or inlining changes can shift whether the warning fires. Warnings depend on middle-end object-size, alias, or builtin modeling, making them sensitive to analysis improvements and regressions.

## Test/build signals
Build/test signals are entirely declarative: 92 source lines, 1 dg-do markers, 1 dg-options markers, 5 dg-warning markers.
