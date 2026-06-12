# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-object-size-17.c

## Purpose
Testsuite role: `compile`. Create a symbol name unique to each tes and object size type. It is part of GCC's object-size builtin regression suite.

## Important APIs/Data Structures
Key builtin coverage: __builtin_object_size Defined functions: test_arrays, test_structs, main. Notable data/layout artifacts: structs Sx, S0, S1, S2, S9, S2x2, S3x5; typedefs size_t; macros concat, CAT, SYM, TEST_FAILURE, bos, size, test, FOLD_ALL, and 2 more. Harness directives present: dg-do, dg-options, dg-warning, dg-final.

## Control Flow
This compile-only variant keeps the same array/struct coverage as `builtin-object-size-16.c` but uses generated symbol names and dump scanning to ensure failure markers are folded away in SSA even without runtime execution.

## Dependencies
Harness dependencies: dg-options=-O0 -fdump-tree-ssa.

## Integration Points
The file plugs into GCC's builtin object-size validation path and, depending on directives, checks either runtime semantics or specific tree-dump/assembler transformations in the middle end.

## Risks
The test is sensitive to exact diagnostic wording or warning selection: assumed to have one element. Dump- or assembler-based checks are fragile against harmless optimization pipeline wording changes.

## Test/Build Signals
Primary mode: compile. Key options: -O0 -fdump-tree-ssa. Final checks: scan-tree-dump-not "failure_on_line" "ssa".
