# Research: sources/gcc/gcc/testsuite/gcc.dg/c11-atomic-2.c

## Purpose
Exercises `_Atomic` type formation, assignments, qualifiers, and diagnostics so GCC's C11 atomic type system matches the standard. File banner: Test for _Atomic in C11. Test of valid assignment cases for arithmetic types.

## Important APIs/Data Structures
Locally defined functions that encode the testcase: `test_simple`, `test_mult`, `test_div`, `test_mod`, `test_plus`, `test_minus`, `test_lshift`, `test_rshift`, `test_and`, `test_xor`, and 1 more. Key macros: `TEST_ASSIGN`, `TEST_ASSIGN_ARITHR`, `TEST_ASSIGN_ARITHBOTH`, `TEST_ASSIGN_INTR`, `TEST_ASSIGN_INTBOTH`.

## Control Flow
Control flow is organized through helper routines such as `test_simple`, `test_mult`, `test_div`, `test_mod`, `test_plus`, and 6 more that encode the cases GCC must accept, reject, or optimize. Because the testcase is compile-only, the interesting path is front-end parsing plus middle-end warning emission rather than runtime behavior.

## Dependencies
The file is largely self-contained and leans on GCC builtins or plain declarations instead of external headers. DejaGnu drives it with option sets such as `-std=c11 -pedantic-errors`.

## Integration Points
Its integration point is mostly through the C front end, standard library pattern recognition, or optimizer transformations rather than an explicit `__builtin_*` call. The harness judges success from diagnostics or execution outcome without extra artifact scans. For the C11 cases, the main integration point is the C parser and semantic analyzer enforcing standard-specific rules.

## Risks
Main risk is regression masking: small, focused tests cover narrow semantics and may miss interactions outside the encoded cases.

## Test/Build Signals
Harness mode is `compile` with options `-std=c11 -pedantic-errors`. Inline expectations record 0 warnings, 0 errors, 0 final scans, and 0 skip directives. The file relies on successful compile, link, or run completion rather than inline diagnostic counts.
