# Research: sources/gcc/gcc/d/dmd/root/complex_t.h

## Purpose
Provides a front-end complex-number value type for toolchains that cannot rely on native complex support.

## Important APIs/data structures
`complex_t` stores `real_t re` and `real_t im`, implements arithmetic operators `+`, `-`, unary `-`, `*`, `/`, boolean conversion, equality/inequality, and helper accessors `creall` and `cimagl`.

## Control flow
This is value-level math support for compile-time or semantic operations. Division uses the standard branch that scales by the larger component to reduce overflow/underflow risk.

## Dependencies
Depends on `ctfloat.h` for `real_t` and floating helpers such as `CTFloat::fabs` and constant zero.

## Integration points
Feeds compile-time numeric handling and expression constant support. `expr.cc` eventually lowers complex literals using `creall`/`cimagl`-style extraction logic on stored values.

## Risks
The implementation is intentionally lightweight, so behavior is constrained by `real_t` and `CTFloat` correctness. There is no explicit NaN/infinity policy in the operators beyond what the underlying floating helpers provide.

## Test/build signals
Signals include correct complex arithmetic for constant expressions and stable conversion to backend complex literals.
