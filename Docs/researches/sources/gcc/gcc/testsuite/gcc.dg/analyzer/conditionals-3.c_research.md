# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/conditionals-3.c

## Purpose
This file is a GCC analyzer testsuite input focused on path-sensitive conditional reasoning, branch correlation, and transitivity configuration. It encodes the scenario through `__analyzer_only_called_when_flag_a_true`, `__analyzer_only_called_when_flag_b_true`, `test_1`. The expected signal is expressed through diagnostics such as `"TRUE"`; `"TRUE"`; `"UNKNOWN"`; `"UNKNOWN"`; `"TRUE"`.

## Important APIs/Data Structures
Defined functions: `__analyzer_only_called_when_flag_a_true`, `__analyzer_only_called_when_flag_b_true`, `test_1`. Notable called APIs/builtins: `__analyzer_eval`. Analyzer-only hooks: `__analyzer_only_called_when_flag_a_true`, `__analyzer_eval`, `__analyzer_only_called_when_flag_b_true`.

## Control Flow
The scenario is split across 3 defined functions, led by `__analyzer_only_called_when_flag_a_true`, `__analyzer_only_called_when_flag_b_true`, `test_1`. Control flow uses 2 `if` constructs to force distinct analyzer states.

## Dependencies
Includes: `analyzer-decls.h`. Quoted local/test headers are part of the file contract: `analyzer-decls.h`. Build behavior depends on explicit options: `"-fno-analyzer-state-merge"`.

## Integration Points
Analyzer intrinsics in use: `__analyzer_only_called_when_flag_a_true`, `__analyzer_eval`, `__analyzer_only_called_when_flag_b_true`. DejaGnu expectations are attached inline through `dg-warning` directives. `analyzer-decls.h` supplies test-only analyzer hooks used to assert facts or dump internal state.

## Risks
The main risk is a subtle analyzer behavior change that alters path feasibility or symbolic values without producing a normal compile failure.

## Test/Build Signals
dg-additional-options: `"-fno-analyzer-state-merge"`. dg-warning: `"TRUE"`; `"TRUE"`; `"UNKNOWN"`; `"UNKNOWN"`; `"TRUE"`.
