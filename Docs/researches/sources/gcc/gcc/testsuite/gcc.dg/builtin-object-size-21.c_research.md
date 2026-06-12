# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-object-size-21.c

## Purpose
Testsuite role: `compile`. It is part of GCC's object-size builtin regression suite.

## Important APIs/Data Structures
Key builtin coverage: __builtin_object_size The test exercises object-size modes 0, 1, 2, 3. Defined functions: test_axm3, test_axmx. Notable data/layout artifacts: structs Ax_m3, Ax_mx; typedefs size_t; macros PTRDIFF_MAX, bos0, bos1, bos2, bos3, A. Harness directives present: dg-do, dg-options, dg-require-effective-target, dg-error.

## Control Flow
Defined functions: test_axm3, test_axmx.

## Dependencies
Harness dependencies: dg-options=-Wall -fdump-tree-optimized; dg-require-effective-target=large_initializer.

## Integration Points
The file plugs into GCC's builtin object-size validation path and, depending on directives, checks either runtime semantics or specific tree-dump/assembler transformations in the middle end.

## Risks
The test is sensitive to exact diagnostic wording or warning selection: too large. Target gating means failures may be configuration-specific rather than universally reproducible.

## Test/Build Signals
Primary mode: compile. Key options: -Wall -fdump-tree-optimized.
