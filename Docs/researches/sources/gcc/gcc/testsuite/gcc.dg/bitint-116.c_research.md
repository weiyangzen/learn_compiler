# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-116.c

## Purpose
Regression test for aliasing and reinterpretation of `_Complex float` storage as `_BitInt(33)` through a `may_alias` typedef.

## Important APIs/Data Structures
Typedef `B` as `_BitInt(33) __attribute__((may_alias))` and function `foo(_Complex float x)` returning `*(B *)&x`.

## Control Flow
Single return statement that type-puns the input parameter.

## Dependencies
Requires `-std=c23 -O2`.

## Integration Points
Exercises alias-set handling and load lowering when a nonstandard integer type reads the representation of a complex float.

## Risks
Type-punning through `may_alias` is a known optimizer stress point. `_BitInt` adds another unusual mode to that machinery.

## Test/Build Signals
Compile-only signal.
