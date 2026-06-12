# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/data-model-20a.c

## Purpose
This file is a GCC analyzer testsuite input focused on core data-model behavior for locals, pointers, arrays, globals, unions, and heap objects. It encodes the scenario through `test`. The expected signal is expressed through diagnostics such as `"double-'free'"`; `"leak"`.

## Important APIs/Data Structures
Defined functions: `test`. Named data structures/types: `struct foo`. Notable called APIs/builtins: `malloc`, `free`.

## Control Flow
One defined entry point (`test`) carries the entire scenario. Control flow uses 2 `if` constructs, 2 `for` constructs to force distinct analyzer states.

## Dependencies
Includes: `stdlib.h`. Build behavior depends on explicit options: `"-Wno-analyzer-too-complex"`.

## Integration Points
DejaGnu expectations are attached inline through `dg-bogus` directives.

## Risks
Primary regression risk is loss of precision around double free/close, infinite-loop / complexity, which would show up as missing warnings, changed note paths, or new false positives. `dg-bogus` expectations mean over-reporting is a first-class failure mode. Library summary drift would directly affect the expected analyzer state transitions.

## Test/Build Signals
dg-additional-options: `"-Wno-analyzer-too-complex"`. dg-bogus: `"double-'free'"`; `"leak"`.
