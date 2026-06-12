# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-by-value-18a_x.c

## Purpose
Builds the caller-side harness for floating-point or complex-member structs generated through the shared `fp-struct-*` helper headers by creating globals, initializing them, and routing them through direct, helper, and sometimes variadic calls.

## Important APIs/Data Structures
Key macros include `T`. Direct function bodies in this file include `struct_by_value_18a_x`.

## Control Flow
The x-side files generally allocate batches of globals, initialize them with arithmetic patterns, and invoke direct, interleaved, and often variadic call paths so the same struct shapes travel through multiple argument placements.

## Dependencies
Direct includes: `compat-common.h`, `fp-struct-defs.h`, `fp-struct-check.h`, `fp-struct-test-by-value-x.h`. It depends on `compat-common.h` for the `fails` counter and debug/failure macros that convert mismatches into testsuite-visible failures.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails.

## Risks
Extended floating-point formats are especially fragile because front ends and back ends may disagree about size, padding, or register class selection.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build. Runtime success is signaled by completing without `abort` and, for debug-enabled runs, without incrementing the shared failure state. Several harnesses also gate success on the shared `fails` counter reaching zero at the end of the top-level test function.
