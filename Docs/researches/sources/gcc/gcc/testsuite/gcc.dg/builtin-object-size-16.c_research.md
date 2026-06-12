# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-object-size-16.c

## Purpose
Testsuite role: `run`. It is part of GCC's object-size builtin regression suite.

## Important APIs/Data Structures
Key builtin coverage: __builtin_object_size, __builtin_printf, __builtin_abort Defined functions: test_arrays, test_structs, main. Notable data/layout artifacts: structs Sx, S0, S1, S2, S9, S2x2, S3x5; typedefs size_t; macros TEST_FAILURE, bos, size, test, T, X, F0, F1, and 2 more. Harness directives present: dg-do, dg-options, dg-warning.

## Control Flow
Two noinline helpers, `test_arrays` and `test_structs`, enumerate fixed expectations through the `T` macro. The macro expands every probe into four builtin-mode checks and records failures in `nfails`, allowing the test to compare -O0 behavior against the optimized baseline/fallback convention.

## Dependencies
Harness dependencies: dg-options=-O0.

## Integration Points
The file plugs into GCC's builtin object-size validation path and, depending on directives, checks either runtime semantics or specific tree-dump/assembler transformations in the middle end.

## Risks
The test is sensitive to exact diagnostic wording or warning selection: assumed to have one element.

## Test/Build Signals
Primary mode: run. Key options: -O0.
