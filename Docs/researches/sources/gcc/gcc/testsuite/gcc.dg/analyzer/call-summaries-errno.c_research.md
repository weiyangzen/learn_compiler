# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/call-summaries-errno.c

## Purpose
This file is a GCC analyzer testsuite input focused on interprocedural call-summary generation and reuse across helper functions and side effects. It encodes the scenario through `sets_errno`, `test_sets_errno`. The expected signal is expressed through diagnostics such as `"TRUE"`.

## Important APIs/Data Structures
Defined functions: `sets_errno`, `test_sets_errno`. Notable called APIs/builtins: `__analyzer_eval`. Analyzer-only hooks: `__analyzer_eval`.

## Control Flow
The scenario is split across 2 defined functions, led by `sets_errno`, `test_sets_errno`.

## Dependencies
Includes: `errno.h`, `analyzer-decls.h`. Quoted local/test headers are part of the file contract: `analyzer-decls.h`. Build behavior depends on explicit options: `"-fanalyzer-call-summaries"`.

## Integration Points
Analyzer intrinsics in use: `__analyzer_eval`. DejaGnu expectations are attached inline through `dg-warning` directives. `analyzer-decls.h` supplies test-only analyzer hooks used to assert facts or dump internal state.

## Risks
The main risk is a subtle analyzer behavior change that alters path feasibility or symbolic values without producing a normal compile failure.

## Test/Build Signals
dg-additional-options: `"-fanalyzer-call-summaries"`. dg-warning: `"TRUE"`.
