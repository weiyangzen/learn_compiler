# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/scalar-by-value-x.h

## Purpose
Declares the fixed and variadic call sites used by the positional scalar-by-value ABI tests.

## Important APIs/Data Structures
Key macros include `DBG`, `TEST_FUNCS`. The file mainly works through extern entry points such as `_f0`, `_f1`, `_f2`, `_f3`, `_f4`, `_f5`, `_f6`, `_f7`, `_f8`, `_f9`, `_fv`. `TEST_FUNCS` is the main API surface: it declares ten fixed-arity call shapes and one variadic call shape for each tested scalar/padding combination.

## Control Flow
The header participates by macro expansion rather than normal control flow. Including TUs bind concrete types and constants, then expand the macro-generated fixed-arity and variadic call shapes.

## Dependencies
Direct includes: `stdio.h`.

## Integration Points
It is a shared helper consumed by sibling files in the `scalar-by-value` test family, not a standalone executable test.

## Risks
The main risk is ABI drift between translation units compiled with slightly different target options or warning/attribute configurations.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
