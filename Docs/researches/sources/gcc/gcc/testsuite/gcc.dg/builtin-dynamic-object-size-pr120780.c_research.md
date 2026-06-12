# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-dynamic-object-size-pr120780.c

## Purpose
Testsuite role: `run`. It validates recovered container sizes when a pointer to an interior member is converted back to its enclosing object via `__builtin_offsetof`.

## Important APIs/Data Structures
Key builtin coverage: __builtin_offsetof, __builtin_dynamic_object_size, __builtin_malloc, __builtin_free The test exercises dynamic-object-size modes 1. Defined functions: test1_child, test1, test2_child, test2, test3_child, test3, test4_child, test4, and 3 more. Notable data/layout artifacts: structs inner, container, container2, container3, container4, container5; typedefs size_t; macros NUM_MCAST_RATE, MIN, MAX. Harness directives present: dg-do, dg-options.

## Control Flow
Each `testN_child` reconstructs the container pointer from an interior member and checks the resulting sizes; each outer `testN` allocates a chosen byte count, passes the interior view down, and frees the allocation. `main` repeats each scenario with full, truncated, and heavily shortened sizes.

## Dependencies
Includes "builtin-object-size-common.h". Harness dependencies: dg-options=-O2.

## Integration Points
The file plugs into GCC's builtin object-size validation path and, depending on directives, checks either runtime semantics or specific tree-dump/assembler transformations in the middle end.

## Risks
Main risk is backend or middle-end drift changing builtin folding, inferred sizes, or harness-visible diagnostics.

## Test/Build Signals
Primary mode: run. Key options: -O2.
