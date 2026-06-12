# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-by-value-22_x.c

## Purpose
Builds the caller-side harness for variably sized structs that contain VLA members and optional leading metadata fields by creating globals, initializing them, and routing them through direct, helper, and sometimes variadic calls.

## Important APIs/Data Structures
Locally defined aggregate types include `S`. Key macros include `T`, `S`, `U`. Direct function bodies in this file include `struct_by_value_22_x`.

## Control Flow
The file uses self-inclusion plus a `T(...)` case table to generate many VLA-in-struct scenarios. The outer harness sweeps `n` from small values through larger spaced values, builds stack-resident structs, and passes them by value through a variadic boundary twice per case.

## Dependencies
Direct includes: `compat-common.h`, `mixed-struct-defs.h`, `mixed-struct-init.h`, `struct-by-value-22_x.c`. It depends on `compat-common.h` for the `fails` counter and debug/failure macros that convert mismatches into testsuite-visible failures. Several numbered variants share helper headers so the same aggregate catalog can be tested under many by-value calling patterns without redefining the underlying layouts.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails.

## Risks
The self-inclusion pattern and VLA-in-struct usage are harder to reason about than the other numbered tests and can break under front-end feature gating.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build. Runtime success is signaled by completing without `abort` and, for debug-enabled runs, without incrementing the shared failure state. Several harnesses also gate success on the shared `fails` counter reaching zero at the end of the top-level test function.
