# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/data-model-23.c

## Purpose
This file is a GCC analyzer testsuite input focused on core data-model behavior for locals, pointers, arrays, globals, unions, and heap objects. It encodes the scenario through `__attribute__`, `test_1`, `test_2`, `test_3`. The expected signal is expressed through diagnostics such as `"FALSE"`; `"TRUE"`; `"FALSE"`; `"TRUE"`; `"FALSE"`.

## Important APIs/Data Structures
Defined functions: `__attribute__`, `test_1`, `test_2`, `test_3`. Notable called APIs/builtins: `hide`, `__analyzer_eval`. Analyzer-only hooks: `__analyzer_eval`.

## Control Flow
The scenario is split across 4 defined functions, led by `__attribute__`, `test_1`, `test_2`, `test_3`. Control flow uses 1 `if` construct to force distinct analyzer states.

## Dependencies
Includes: `analyzer-decls.h`. Quoted local/test headers are part of the file contract: `analyzer-decls.h`.

## Integration Points
Analyzer intrinsics in use: `__analyzer_eval`. DejaGnu expectations are attached inline through `dg-warning` directives. `analyzer-decls.h` supplies test-only analyzer hooks used to assert facts or dump internal state.

## Risks
The main risk is a subtle analyzer behavior change that alters path feasibility or symbolic values without producing a normal compile failure.

## Test/Build Signals
dg-warning: `"FALSE"`; `"TRUE"`; `"FALSE"`; `"TRUE"`; `"FALSE"`.
