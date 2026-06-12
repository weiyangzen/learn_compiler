# Research: sources/distcc/src/timeval.h

## Purpose
Declares the portable timeval subtraction helper used by distcc utility code.

## Important APIs/data structures
- `timeval_subtract(struct timeval *result, struct timeval *x, struct timeval *y)` is the only declared API.

## Control flow
No logic is present in the header.

## Dependencies
Requires `struct timeval` visibility from system headers before inclusion.

## Integration points
Included by any module that wants GNU-style timeval subtraction without duplicating the implementation.

## Risks
The mutating-input behavior is not documented here, so callers need to know the implementation semantics from `timeval.c` or upstream GNU conventions.

## Test/build signals
Linkage to `timeval.c` and correct inclusion ordering for `struct timeval` are the relevant build signals.
