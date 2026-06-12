# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/data-model-16.c

## Purpose
This file is a GCC analyzer testsuite input focused on core data-model behavior for locals, pointers, arrays, globals, unions, and heap objects. It encodes the scenario through `test`, `test_2`, `test_3`. The expected signal is expressed through diagnostics such as `"TRUE"`; `"FALSE"`.

## Important APIs/Data Structures
Defined functions: `test`, `test_2`, `test_3`. Notable called APIs/builtins: `foo`, `__analyzer_eval`. Analyzer-only hooks: `__analyzer_eval`.

## Control Flow
The scenario is split across 3 defined functions, led by `test`, `test_2`, `test_3`. Control flow uses 2 `goto` constructs to force distinct analyzer states. Non-structured jumps are part of the test surface, exercising CFG construction beyond plain C branches.

## Dependencies
Includes: `analyzer-decls.h`. Quoted local/test headers are part of the file contract: `analyzer-decls.h`. Execution context is constrained by directives such as `dg-require-effective-target label_values`.

## Integration Points
Analyzer intrinsics in use: `__analyzer_eval`. DejaGnu expectations are attached inline through `dg-warning` directives. `analyzer-decls.h` supplies test-only analyzer hooks used to assert facts or dump internal state.

## Risks
Non-trivial language/target features are involved, so CFG lowering and target-specific modeling are part of the risk surface.

## Test/Build Signals
dg-require-effective-target: `label_values`. dg-warning: `"TRUE"`; `"FALSE"`.
