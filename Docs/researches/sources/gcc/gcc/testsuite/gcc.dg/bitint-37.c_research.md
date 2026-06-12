# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-37.c

## Purpose
Tiny optimizer regression test for bitwise-and of a 575-bit global with constant `1`.

## Important APIs/Data Structures
Global `_BitInt(575) e` and function `foo(void)` returning `e & 1`.

## Control Flow
Single return expression.

## Dependencies
Requires `bitint575` and `-O1`.

## Integration Points
Exercises mode selection and simplification for wide bitwise operations under optimization.

## Risks
Despite its size, this kind of file usually corresponds to a previous ICE or wrong-code issue in combine/fold paths for unusual modes.

## Test/Build Signals
Compile-only signal.
