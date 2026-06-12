# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-20.c

## Purpose
Negative companion to `bitint-19.c` that records currently unsupported complex-plus-`_BitInt` combinations once the `_BitInt` width exceeds the corresponding standard integer rank.

## Important APIs/Data Structures
Function `foo` uses `_BitInt(__SIZEOF_INT__ * __CHAR_BIT__ + 1)` with `_Complex int`, and optionally `_BitInt(575)` with `_Complex long long`, expecting `dg-message "unsupported"` notes on each arithmetic expression.

## Control Flow
Straight-line expression statements exist solely to trigger semantic analysis and unsupported-operation reporting.

## Dependencies
Requires `-std=gnu23` and a `bitint` target, with the wider long-long case gated by `bitint575`.

## Integration Points
Exercises unsupported-operation reporting for complex arithmetic outside the supported rank combinations.

## Risks
If support is ever extended, this file will need to change. Until then it protects against silent acceptance or compiler crashes in an unsupported corner.

## Test/Build Signals
Compile-only signal through the expected `unsupported` messages.
