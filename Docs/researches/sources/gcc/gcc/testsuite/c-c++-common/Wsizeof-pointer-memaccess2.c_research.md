# Research: sources/gcc/gcc/testsuite/c-c++-common/Wsizeof-pointer-memaccess2.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wall, -Wno-array-bounds, -Wno-c, -Wno-sizeof-array-argument, -Wno-stringop-truncation. It uses the Wsizeof-pointer-memaccess2 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- Function definitions under test: f1, f2, f3, f4.
- Declared helper/prototype surface: memset, memcpy, memmove, strncpy, strncat, stpncpy.
- Preprocessor fixtures: bos, bos0, memset, memcpy, memmove, strncpy, and 2 more.
- Struct data carriers: A, B.

## Control flow
Top-level executable coverage comes from f1, f2, f3, f4. Most coverage is expressed through static initializers, declarations, or single expressions instead of deeper statement flow.

## Dependencies
Declared external or forward APIs: memset, memcpy, memmove, strncpy, strncat, stpncpy. Library-facing calls under test: memcpy, memmove, memset, strcpy, strncpy, strncat, and 1 more. Compiler builtins referenced: __builtin_object_size, __builtin___memset_chk, __builtin___memcpy_chk, __builtin___memmove_chk, __builtin___strncpy_chk, __builtin___strncat_chk, and 2 more.

## Integration points
DejaGnu action: compile. Primary harness options: -Wall -O2 -Wno-array-bounds -Wno-sizeof-array-argument -Wno-stringop-truncation -ftrack-macro-expansion=0, -Wall -O2 -Wno-array-bounds -Wno-sizeof-array-argument -Wno-stringop-truncation -Wno-c++-compat -ftrack-macro-expansion=0" {target c. Target or language gating appears in c. The integration contract is the inline `dg-*` expectations in Wsizeof-pointer-memaccess2.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Optimization is part of the stimulus, so early folding or inlining changes can shift whether the warning fires. Warnings depend on middle-end object-size, alias, or builtin modeling, making them sensitive to analysis improvements and regressions.

## Test/build signals
Build/test signals are entirely declarative: 487 source lines, 1 dg-do markers, 2 dg-options markers, 124 dg-warning markers, 2 dg-prune-output markers.
