# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-align-2_x.c

## Purpose
Defines the producer side of the alignment test: globals, by-value pass-through functions, and return-value helpers for every struct variant.

## Important APIs/Data Structures
Key macros include `SETUP`, `CHECK`. Direct function bodies in this file include `struct_align_2_x`.

## Control Flow
The producer side seeds one or more globals for every struct variant, then exposes by-value pass-through helpers and return-by-value helpers. The exported top-level test function iterates through every enabled layout variant.

## Dependencies
Direct includes: `limits.h`, `compat-common.h`, `struct-align-2.h`. It depends on `compat-common.h` for the `fails` counter and debug/failure macros that convert mismatches into testsuite-visible failures.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails.

## Risks
The main risk is ABI drift between translation units compiled with slightly different target options or warning/attribute configurations.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build. Runtime success is signaled by completing without `abort` and, for debug-enabled runs, without incrementing the shared failure state. Several harnesses also gate success on the shared `fails` counter reaching zero at the end of the top-level test function.
