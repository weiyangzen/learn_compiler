# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/attr-format-1.c

## Purpose
This file is a GCC analyzer testsuite input focused on format-string attribute modeling, including null-termination and uninitialized-buffer checks. It encodes the scenario through `test_empty`, `test_percent_s`, `test_unterminated_format`, `test_uninitialized_format`. The expected signal is expressed through diagnostics such as `"stack-based buffer over-read"`; `"use of uninitialized value 'fmt\\\[0\\\]'"`.

## Important APIs/Data Structures
Defined functions: `test_empty`, `test_percent_s`, `test_unterminated_format`, `test_uninitialized_format`. Notable called APIs/builtins: `my_printf`.

## Control Flow
The scenario is split across 4 defined functions, led by `test_empty`, `test_percent_s`, `test_unterminated_format`, `test_uninitialized_format`.

## Dependencies
The file is largely self-contained and depends mainly on the analyzer-aware testsuite harness.

## Integration Points
DejaGnu expectations are attached inline through `dg-warning` directives.

## Risks
Primary regression risk is loss of precision around uninitialized read, buffer over-read, which would show up as missing warnings, changed note paths, or new false positives.

## Test/Build Signals
dg-warning: `"stack-based buffer over-read"`; `"use of uninitialized value 'fmt\\\[0\\\]'"`.
