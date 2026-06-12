# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-by-value-17a_y.c

## Purpose
Builds the callee-side harness for floating-point or complex-member structs generated through the shared `fp-struct-*` helper headers by defining initializers or validators that confirm every received struct member matches the expected sequence.

## Important APIs/Data Structures
The file is mostly declarative and contributes types, macros, or includes rather than standalone executable logic.

## Control Flow
The y-side files mirror the x-side contracts by defining the initializers or validators that confirm each incoming struct instance still carries the expected per-field progression. Many variants also walk `va_list` to validate variadic by-value passing.

## Dependencies
Direct includes: `stdarg.h`, `compat-common.h`, `fp-struct-defs.h`, `fp-struct-init.h`, `fp-struct-test-by-value-y.h`. It depends on `compat-common.h` for the `fails` counter and debug/failure macros that convert mismatches into testsuite-visible failures.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails.

## Risks
Extended floating-point formats are especially fragile because front ends and back ends may disagree about size, padding, or register class selection.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
