# Research: sources/gcc/gcc/config/aarch64/fractional-cost.h

## Purpose
Defines a small saturating fixed-point helper used for GCC AArch64 cost modeling when integer costs need exact fractional intermediate computations.

## Important APIs/Data Structures
The central type is `fractional_cost`, backed by `uint64_t m_value` and constant `SCALE = 11531520`. Important APIs are the integer and ratio constructors, arithmetic operators, relational operators, `ceil()`, `scale()`, `as_double()`, and the non-member operator overloads with `uint32_t`.

## Control Flow
There is no complex control flow, but each operator explicitly saturates on overflow or underflow. The ratio constructor checks representability with `gcc_checking_assert`, `ceil()` rounds upward and saturates to `uint32_t`, and `scale()` uses wide-int division with ceiling semantics.

## Dependencies
Depends on GCC utility macros and types such as `CEIL`, `gcc_checking_assert`, `widest_int`, and `wi::div_ceil`. It is designed for target cost code, especially SVE-related calculations where reciprocal widths must be exact.

## Integration Points
This helper plugs into AArch64 tuning and vector cost computations elsewhere in the backend. It provides a cheaper, more exact alternative to general-purpose numeric abstractions like `sreal` for this narrow domain.

## Risks
The type deliberately treats unexpected inexact denominators as bugs, so callers must keep inputs within the representable design set. Saturating behavior is practical for compiler heuristics, but it can mask oversized intermediate values if callers assume mathematical exactness.

## Test/Build Signals
The strongest signals are unit-style cost-model tests or checking builds that hit the assertion for unsupported denominators. Because the implementation is inline, ordinary target builds also validate compilation and operator usability broadly.
