# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/data-model-13.c

## Purpose
This file is a GCC analyzer testsuite input focused on core data-model behavior for locals, pointers, arrays, globals, unions, and heap objects. It encodes the scenario through `test_1`, `test_2`. The expected signal is expressed through diagnostics such as `"leak of 'global_union.ptr_val' "`; `"allocated here"`.

## Important APIs/Data Structures
Defined functions: `test_1`, `test_2`. Notable called APIs/builtins: `malloc`.

## Control Flow
The scenario is split across 2 defined functions, led by `test_1`, `test_2`.

## Dependencies
Includes: `stdlib.h`.

## Integration Points
DejaGnu expectations are attached inline through `dg-warning`, `dg-message` directives.

## Risks
Primary regression risk is loss of precision around resource leak, which would show up as missing warnings, changed note paths, or new false positives. Library summary drift would directly affect the expected analyzer state transitions.

## Test/Build Signals
dg-warning: `"leak of 'global_union.ptr_val' "`. dg-message: `"allocated here"`.
