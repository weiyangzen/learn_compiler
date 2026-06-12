# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-align-2_y.c

## Purpose
Defines the consumer side of the alignment test: field checkers that validate globals, arrays, arguments, and returned aggregates for every struct variant.

## Important APIs/Data Structures
Key macros include `TEST`. The file mainly works through extern entry points such as `NAME`.

## Control Flow
The consumer side checks each variant in four contexts: global storage, global arrays where present, by-value arguments, and returned aggregates. Debug output is variant-scoped so the failing layout mode is easy to identify.

## Dependencies
Direct includes: `limits.h`, `compat-common.h`, `struct-align-2.h`. It depends on `compat-common.h` for the `fails` counter and debug/failure macros that convert mismatches into testsuite-visible failures.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails.

## Risks
The main risk is ABI drift between translation units compiled with slightly different target options or warning/attribute configurations.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build. Runtime success is signaled by completing without `abort` and, for debug-enabled runs, without incrementing the shared failure state.
