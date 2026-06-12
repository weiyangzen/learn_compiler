# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/conditionals-notrans.c

## Purpose
This file is a GCC analyzer testsuite input focused on path-sensitive conditional reasoning, branch correlation, and transitivity configuration. It encodes the scenario through `test`, `test_2`, `test_3`, `test_range_int_gt_lt`, `test_range_float_gt_lt`, `test_range_int_ge_lt`, plus 6 more function(s). The expected signal is expressed through diagnostics such as `"TRUE"`; `"FALSE"`; `"TRUE"`; `"UNKNOWN"`; `"TRUE"`.

## Important APIs/Data Structures
Defined functions: `test`, `test_2`, `test_3`, `test_range_int_gt_lt`, `test_range_float_gt_lt`, `test_range_int_ge_lt`, `test_range_float_ge_lt`, `test_range_int_gt_le`, `test_range_float_gt_le`, `test_range_int_ge_le`, `test_range_float_ge_le`, `test_float_selfcmp`. Notable called APIs/builtins: `__analyzer_eval`. Analyzer-only hooks: `__analyzer_eval`.

## Control Flow
The scenario is split across 12 defined functions, led by `test`, `test_2`, `test_3`, `test_range_int_gt_lt`, `test_range_float_gt_lt`, `test_range_int_ge_lt`, `test_range_float_ge_lt`, `test_range_int_gt_le`, plus 4 more helpers. Control flow uses 23 `if` constructs to force distinct analyzer states.

## Dependencies
Includes: `analyzer-decls.h`. Quoted local/test headers are part of the file contract: `analyzer-decls.h`. Build behavior depends on explicit options: `"-fno-analyzer-transitivity"`.

## Integration Points
Analyzer intrinsics in use: `__analyzer_eval`. DejaGnu expectations are attached inline through `dg-warning` directives. `analyzer-decls.h` supplies test-only analyzer hooks used to assert facts or dump internal state.

## Risks
The main risk is a subtle analyzer behavior change that alters path feasibility or symbolic values without producing a normal compile failure.

## Test/Build Signals
dg-additional-options: `"-fno-analyzer-transitivity"`. dg-warning: `"TRUE"`; `"FALSE"`; `"TRUE"`; `"UNKNOWN"`; `"TRUE"`.
