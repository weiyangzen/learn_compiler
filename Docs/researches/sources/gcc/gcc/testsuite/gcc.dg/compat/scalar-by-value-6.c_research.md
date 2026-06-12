# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/scalar-by-value-6.c

## Purpose
Lists the concrete scalar and complex scalar instantiations shared by both compile variants of the positional by-value test.

## Important APIs/Data Structures
The file is mostly declarative and contributes types, macros, or includes rather than standalone executable logic.

## Control Flow
This file is pure instantiation data: each `TEST_FUNCS(...)` line expands into one family of declarations or definitions depending on whether the caller-side or callee-side header included it.

## Dependencies
This file has no textual includes of its own.

## Integration Points
It is a shared helper consumed by sibling files in the `scalar-by-value` test family, not a standalone executable test.

## Risks
Extended floating-point formats are especially fragile because front ends and back ends may disagree about size, padding, or register class selection.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
