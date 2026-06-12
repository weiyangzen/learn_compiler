# Research: sources/gcc/gcc/testsuite/c-c++-common/Wrestrict.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wrestrict. It uses the Wrestrict scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior. The header ties the case to PR 35503 - Warn about restricted pointers.

## Important APIs/data structures
- Function definitions under test: test_memcpy_cst, test_memcpy_range, test_memcpy_anti_range, object, test_memcpy_var, test_memcpy_memarrray, and 10 more.
- Declared helper/prototype surface: memcpy, mempcpy, memmove, stpcpy, strcat, strcpy, and 8 more.
- Preprocessor fixtures: LINE, restrict, T.
- Struct data carriers: MemArrays, MemberArrays.

## Control flow
Top-level executable coverage comes from test_memcpy_cst, test_memcpy_range, test_memcpy_anti_range, object, test_memcpy_var, test_memcpy_memarrray, and 10 more. Control constructs exercised include 24 if, 18 for, 13 while. There are 4 switch labels, which is relevant for fallthrough-oriented matching.

## Dependencies
Direct includes: "../gcc.dg/range.h". Declared external or forward APIs: memcpy, mempcpy, memmove, stpcpy, strcat, strcpy, and 8 more. Library-facing calls under test: memcpy, memmove, mempcpy, strcpy, strncpy, strcat, and 2 more.

## Integration points
DejaGnu action: compile. Primary harness options: -O2 -Wrestrict -ftrack-macro-expansion=0. Target or language gating appears in { lp64 || llp64, ilp32. The integration contract is the inline `dg-*` expectations in Wrestrict.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
Some expectations are marked `xfail`, so behavior is known to vary across targets or optimization pipelines. Optimization is part of the stimulus, so early folding or inlining changes can shift whether the warning fires. The case spans both C and C++ parsing modes, which raises the chance of language-version-specific drift. Warnings depend on middle-end object-size, alias, or builtin modeling, making them sensitive to analysis improvements and regressions.

## Test/build signals
Build/test signals are entirely declarative: 989 source lines, 1 dg-do markers, 1 dg-options markers, 159 dg-warning markers.
