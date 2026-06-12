# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/data-model-15.c

## Purpose
This file is a GCC analyzer testsuite input focused on core data-model behavior for locals, pointers, arrays, globals, unions, and heap objects. It encodes the scenario through `test_1`, `test_2`, `test_3`. The file is mainly a compile/analyze regression probe rather than a warning-heavy negative test.

## Important APIs/Data Structures
Defined functions: `test_1`, `test_2`, `test_3`. Named data structures/types: `struct coord`, `struct tri`. Notable called APIs/builtins: `memset`.

## Control Flow
The scenario is split across 3 defined functions, led by `test_1`, `test_2`, `test_3`.

## Dependencies
Includes: `string.h`.

## Integration Points
The test integrates directly with the GCC testsuite harness through inline expectation comments rather than runtime assertions.

## Risks
The main risk is a subtle analyzer behavior change that alters path feasibility or symbolic values without producing a normal compile failure.

## Test/Build Signals
The file carries few explicit DejaGnu directives; its main signal is that it must compile and analyze successfully.
