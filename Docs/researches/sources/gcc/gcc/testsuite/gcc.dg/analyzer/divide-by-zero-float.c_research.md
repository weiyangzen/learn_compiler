# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/divide-by-zero-float.c

## Purpose
This file is a GCC analyzer testsuite input focused on zero-value propagation through calls, fields, and expressions that should or should not end in division warnings. It encodes the scenario through `test_1`, `__attribute__`, `test_2`, `test_3`. The expected signal is expressed through diagnostics such as `"division by zero \\\[-Wanalyzer-div-by-zero\\\]"`; `"division by zero \\\[-Wanalyzer-div-by-zero\\\]"`; `"division by zero \\\[-Wanalyzer-div-by-zero\\\]"`; `"value originates here"`.

## Important APIs/Data Structures
Defined functions: `test_1`, `__attribute__`, `test_2`, `test_3`. Notable called APIs/builtins: `get_zero`.

## Control Flow
The scenario is split across 4 defined functions, led by `test_1`, `__attribute__`, `test_2`, `test_3`.

## Dependencies
The file is largely self-contained and depends mainly on the analyzer-aware testsuite harness.

## Integration Points
DejaGnu expectations are attached inline through `dg-warning`, `dg-message` directives.

## Risks
Primary regression risk is loss of precision around divide-by-zero, which would show up as missing warnings, changed note paths, or new false positives.

## Test/Build Signals
dg-warning: `"division by zero \\\[-Wanalyzer-div-by-zero\\\]"`; `"division by zero \\\[-Wanalyzer-div-by-zero\\\]"`; `"division by zero \\\[-Wanalyzer-div-by-zero\\\]"`. dg-message: `"value originates here"`.
