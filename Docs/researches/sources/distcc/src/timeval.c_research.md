# Research: sources/distcc/src/timeval.c

## Purpose
Provides a portable `struct timeval` subtraction helper imported from GNU code for environments where distcc wants a consistent implementation.

## Important APIs/data structures
- `timeval_subtract(struct timeval *result, struct timeval *x, struct timeval *y)` subtracts `y` from `x` and returns whether the result is negative.

## Control flow
The function first normalizes microseconds by borrowing/carrying across the two operands, then computes the difference into `result`, and finally returns `1` if the normalized `x` is still earlier than `y`.

## Dependencies
Only depends on standard time headers and its local declaration header.

## Integration points
This is a generic utility that can be reused by timing-sensitive modules needing portable timeval arithmetic.

## Risks
The function mutates the `y` operand during normalization, which is easy to miss if callers expect pure input arguments. That side effect should be preserved in any refactor because it is part of the inherited GNU semantics.

## Test/build signals
Successful compilation on platforms lacking an equivalent helper is the main build signal. Runtime confidence comes from correct elapsed-time calculations around second/microsecond boundaries.
