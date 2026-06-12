# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/data-model-10.c

## Purpose
This file is a GCC analyzer testsuite input focused on core data-model behavior for locals, pointers, arrays, globals, unions, and heap objects. It encodes the scenario through `test`. The expected signal is expressed through diagnostics such as `"dereference of possibly-NULL '\\*new_table.m_f'"`.

## Important APIs/Data Structures
Defined functions: `test`. Named data structures/types: `struct foo`. Notable called APIs/builtins: `malloc`.

## Control Flow
One defined entry point (`test`) carries the entire scenario. Control flow uses 1 `if` construct to force distinct analyzer states.

## Dependencies
Includes: `stdlib.h`.

## Integration Points
DejaGnu expectations are attached inline through `dg-warning` directives.

## Risks
Primary regression risk is loss of precision around NULL dereference/use, which would show up as missing warnings, changed note paths, or new false positives. Library summary drift would directly affect the expected analyzer state transitions.

## Test/Build Signals
dg-warning: `"dereference of possibly-NULL '\\*new_table.m_f'"`.
