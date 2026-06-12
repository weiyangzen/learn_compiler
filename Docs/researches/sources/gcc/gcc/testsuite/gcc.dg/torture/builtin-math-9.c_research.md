# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-math-9.c

## Purpose
Checks constant folding for the pi-based trig builtins `acospi`, `asinpi`, `atanpi`, `atan2pi`, `cospi`, `sinpi`, and `tanpi`, including sign-of-zero corner cases.

## Important APIs/Data Structures
`test_normal` contains approximate-value checks for representative inputs, while `test_corner` uses `__builtin_signbit` and exact comparisons to verify behavior on zeros, half-integers, and periodic boundary values.

## Control Flow
`main` calls `test_normal()` and `test_corner()`. Each function is a sequence of `if (...) link_error()` checks that should fold away when GCC correctly evaluates the pi-based builtins on constant arguments.

## Dependencies
The file depends on target support for `foldable_pi_based_trigonometry`, optimization, and the external `link_error` oracle.

## Integration Points
This test targets a newer builtin family specialized around multiples of pi. It checks both ordinary constant folding and the exact sign conventions that matter at branch cuts and zero crossings.

## Risks
Pi-based trig folding is sensitive to periodicity normalization and signed-zero handling. The file uses coarse value windows for most normal cases but exact sign checks for the corners.

## Test/Build Signals
`dg-do link` with an `-O0` skip makes this an optimization-only regression. Success means all `link_error` branches disappear after folding.
