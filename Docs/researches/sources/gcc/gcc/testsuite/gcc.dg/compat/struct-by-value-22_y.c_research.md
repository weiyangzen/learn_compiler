# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-by-value-22_y.c

## Purpose
Builds the callee-side harness for variably sized structs that contain VLA members and optional leading metadata fields by defining initializers or validators that confirm every received struct member matches the expected sequence.

## Important APIs/Data Structures
Locally defined aggregate types include `S`. Key macros include `T`.

## Control Flow
For each generated VLA case, the variadic callee reconstructs the same local struct type, extracts two copies from the `va_list`, verifies every array element, optionally checks embedded metadata fields, and reports any mismatch through the debug macros.

## Dependencies
Direct includes: `stdarg.h`, `compat-common.h`, `mixed-struct-defs.h`, `mixed-struct-check.h`, `struct-by-value-22_x.c`. It depends on `compat-common.h` for the `fails` counter and debug/failure macros that convert mismatches into testsuite-visible failures. Several numbered variants share helper headers so the same aggregate catalog can be tested under many by-value calling patterns without redefining the underlying layouts.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails.

## Risks
Variadic paths are a common failure surface here because the ABI can classify fixed and variadic arguments differently.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build. Runtime success is signaled by completing without `abort` and, for debug-enabled runs, without incrementing the shared failure state.
