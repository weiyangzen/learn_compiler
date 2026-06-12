# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-19.c

## Purpose
- Tests unsigned wide division and remainder for several `_BitInt` widths paired with narrower divisors.
- Confirms both direct pointer dereference divisors and indexed divisors behave correctly.

## Important APIs/Data Structures
- `test_135(unsigned _BitInt(135) *p, unsigned _BitInt(39) *q, int i)`
- `test_192(unsigned _BitInt(192) *p, unsigned _BitInt(62) *q, int i)`
- `test_575(unsigned _BitInt(575) *p, unsigned _BitInt(125) *q, int i)`
- Each `p` block stores three inputs followed by four result slots.

## Control Flow
- Each helper computes quotient and remainder variants into `p[3]..p[6]`.
- `main` arranges four independent test blocks per width, calls the helper for each block, and compares the computed result slots against a trailing expected-results region.

## Dependencies
- Requires `target { bitint && int32plus }`.
- No external headers; only `_BitInt` language support.
- `noipa` keeps the arithmetic in callable helpers.

## Integration Points
- Targets backend expansion of unsigned division and modulo on nonstandard widths.
- Uses memory-based calling conventions instead of scalar-only checking.

## Risks
- Division and modulo are common sources of helper-call ABI bugs for wide integers.
- Mixed-width divisor handling can fail if the narrow operand is extended incorrectly.
- Pointer-based result storage can hide aliasing mistakes in optimization passes.

## Test/Build Signals
- `dg-do run` in strict C23 mode.
- Enabled only when `bitint` and `int32plus` are available.
- Expensive optimization and LTO configurations can be skipped.
