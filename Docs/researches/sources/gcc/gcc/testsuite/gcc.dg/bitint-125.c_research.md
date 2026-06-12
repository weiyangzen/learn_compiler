# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-125.c

## Purpose
Compile regression for narrowing the product of an uninitialized `_BitInt(576)` temporary into `_BitInt(575)` under optimization.

## Important APIs/Data Structures
`foo(void)` declares `_BitInt(576) d;`, computes `_BitInt(575) e = d * 42wb;`, and returns `e`; a fallback `int i;` exists for smaller targets.

## Control Flow
Single expression path in one function.

## Dependencies
Requires `-O2 -w` and `__BITINT_MAXWIDTH__ >= 576` for the active path.

## Integration Points
Exercises mode selection and narrowing of multiplication results between adjacent very wide widths.

## Risks
Even though the runtime value is undefined, the compiler still needs to represent the operation safely. This pattern often catches ICEs or invalid simplifications.

## Test/Build Signals
Compile-only signal.
