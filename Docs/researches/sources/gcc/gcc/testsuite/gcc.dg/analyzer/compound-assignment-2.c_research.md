# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/compound-assignment-2.c

## Purpose
This file is a GCC analyzer testsuite input focused on compound assignment into aggregates/unions and whether ownership/lvalue tracking survives the update. It encodes the scenario through `test_1`, `test_2`. The expected signal is expressed through diagnostics such as `"leak of 'aw2.ptrs.0.'" "leak of element 0"`.

## Important APIs/Data Structures
Defined functions: `test_1`, `test_2`. Named data structures/types: `struct array_wrapper`. Notable called APIs/builtins: `malloc`.

## Control Flow
The scenario is split across 2 defined functions, led by `test_1`, `test_2`.

## Dependencies
Includes: `stdlib.h`.

## Integration Points
DejaGnu expectations are attached inline through `dg-warning` directives.

## Risks
Primary regression risk is loss of precision around resource leak, uninitialized read, which would show up as missing warnings, changed note paths, or new false positives. Library summary drift would directly affect the expected analyzer state transitions.

## Test/Build Signals
dg-warning: `"leak of 'aw2.ptrs.0.'" "leak of element 0"`.
