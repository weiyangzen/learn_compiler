# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-120.c

## Purpose
Checks comparison code generation when a standard integer is compared against a `double` cast of `_BitInt(32)`.

## Important APIs/Data Structures
Global `_BitInt(32) b` and `foo(unsigned short p)` returning `p == (double) b`.

## Control Flow
Single comparison return path.

## Dependencies
Requires `-O2`.

## Integration Points
Exercises mixed integer/floating comparison lowering with `_BitInt` on the casted side.

## Risks
Frontend or optimizer bugs could choose the wrong comparison domain or mishandle the casted value range.

## Test/Build Signals
Compile-only signal.
