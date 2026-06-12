# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-dynamic-object-size-19.c

## Purpose
Testsuite role: `compile`. This file is a thin wrapper that `#define`s `__builtin_object_size` as `__builtin_dynamic_object_size` and then includes `builtin-object-size-19.c`. It reuses the same body-level scenarios to verify the dynamic builtin reaches parity or the intended divergence for the corresponding object-size mode.

## Important APIs/Data Structures
Key builtin coverage: __builtin_object_size, __builtin_dynamic_object_size, __builtin_malloc, __builtin_calloc The test exercises object-size modes 0, 1, 2, 3. Defined functions: test_alloc_ptr, call_alloc, call_malloc, call_calloc, test_builtin_ptr. Notable data/layout artifacts: typedefs size_t; macros __builtin_object_size, ATTR, CONCAT, CAT, FAILNAME, FAIL, ELIM, T. Harness directives present: dg-do, dg-options, dg-final.

## Control Flow
Control flow is delegated to the included base test; this wrapper only remaps the builtin name before preprocessing and relies on the base file's branches, loops, and assertions.

## Dependencies
Includes "builtin-object-size-18.c". Harness dependencies: dg-options=-O2 -fdump-tree-optimized.

## Integration Points
Integrates with the object-size suite by preprocessing `builtin-object-size-19.c` under a different builtin mapping. Any semantic drift between `__builtin_object_size` and `__builtin_dynamic_object_size` shows up as a failure in the reused assertions or dump checks.

## Risks
Dump- or assembler-based checks are fragile against harmless optimization pipeline wording changes. Because this file delegates almost all logic to an included base file, regressions can come from either the dynamic builtin itself or from assumptions inherited from the base test.

## Test/Build Signals
Primary mode: compile. Key options: -O2 -fdump-tree-optimized. Final checks: scan-tree-dump-not "not_eliminated" "optimized".
