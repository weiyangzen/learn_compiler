# Research: sources/gcc/gcc/testsuite/c-c++-common/Wsizeof-pointer-memaccess1.c

## Purpose
This file is a GCC c-c++-common testsuite compile-only case for -Wall, -Wno-array-bounds, -Wno-c, -Wno-sizeof-array-argument, -Wno-stringop-overflow, -Wno-stringop-overread. It uses the Wsizeof-pointer-memaccess1 scenario family to lock in diagnostics around suspicious source constructs rather than runtime behavior.

## Important APIs/data structures
- Function definitions under test: f1, f2, f3, f4.
- Declared helper/prototype surface: snprintf, vsnprintf, foo.
- Struct data carriers: A, B.

## Control flow
Top-level executable coverage comes from f1, f2, f3, f4. Most coverage is expressed through static initializers, declarations, or single expressions instead of deeper statement flow.

## Dependencies
Declared external or forward APIs: snprintf, vsnprintf, foo. Compiler builtins referenced: __builtin_va_list, __builtin_alloca.

## Integration points
DejaGnu action: compile. Primary harness options: -Wall -Wno-array-bounds -Wno-sizeof-array-argument -Wno-stringop-overflow -Wno-stringop-overread, -Wall -Wno-array-bounds -Wno-sizeof-array-argument -Wno-c++-compat -Wno-stringop-overflow -Wno-stringop-overread" { target c. Target or language gating appears in c. The integration contract is the inline `dg-*` expectations in Wsizeof-pointer-memaccess1.c, which let the shared c-c++-common harness compare emitted diagnostics against exact source locations.

## Risks
The case spans both C and C++ parsing modes, which raises the chance of language-version-specific drift. Warnings depend on middle-end object-size, alias, or builtin modeling, making them sensitive to analysis improvements and regressions.

## Test/build signals
Build/test signals are entirely declarative: 164 source lines, 1 dg-do markers, 2 dg-options markers, 27 dg-warning markers, 1 dg-prune-output markers.
