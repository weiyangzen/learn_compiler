# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-dynamic-object-size-17.c

## Purpose
Testsuite role: `compile`. This file is a thin wrapper that `#define`s `__builtin_object_size` as `__builtin_dynamic_object_size` and then includes `builtin-object-size-17.c`. It reuses the same body-level scenarios to verify the dynamic builtin reaches parity or the intended divergence for the corresponding object-size mode.

## Important APIs/Data Structures
Key builtin coverage: __builtin_object_size, __builtin_dynamic_object_size Notable data/layout artifacts: macros __builtin_object_size. Harness directives present: dg-do, dg-options, dg-warning, dg-final.

## Control Flow
Control flow is delegated to the included base test; this wrapper only remaps the builtin name before preprocessing and relies on the base file's branches, loops, and assertions.

## Dependencies
Includes "builtin-object-size-17.c". Harness dependencies: dg-options=-O0 -fdump-tree-ssa.

## Integration Points
Integrates with the object-size suite by preprocessing `builtin-object-size-17.c` under a different builtin mapping. Any semantic drift between `__builtin_object_size` and `__builtin_dynamic_object_size` shows up as a failure in the reused assertions or dump checks.

## Risks
The test is sensitive to exact diagnostic wording or warning selection: assumed to have one element. Dump- or assembler-based checks are fragile against harmless optimization pipeline wording changes. Because this file delegates almost all logic to an included base file, regressions can come from either the dynamic builtin itself or from assumptions inherited from the base test.

## Test/Build Signals
Primary mode: compile. Key options: -O0 -fdump-tree-ssa. Final checks: scan-tree-dump-not "failure_on_line" "ssa".
