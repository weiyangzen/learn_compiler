# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-31.c

## Purpose
Runtime test for rounding-mode sensitivity when converting `_BitInt` values to floating-point formats. It verifies that GCC honors the active floating environment instead of assuming one rounding policy.

## Important APIs/Data Structures
Defines conversion helpers from signed and unsigned `_BitInt` widths 135, 192, and 575 to `float`, `double`, `long double`, and `_Float128`, plus macros `check_round` and `check_round_same` that cycle through `FE_TONEAREST`, `FE_DOWNWARD`, `FE_UPWARD`, and `FE_TOWARDZERO`.

## Control Flow
`main` repeatedly changes the rounding mode with `fesetround`, evaluates the same conversion under each mode, and compares against four expected literals. Exact cases use `check_round_same`; boundary cases use `check_round`.

## Dependencies
Requires `fenv`, `hard_float`, IEEE options, and `-frounding-math`. Coverage is also gated by floating mantissa macros and `__BITINT_MAXWIDTH__`.

## Integration Points
Exercises interaction between `_BitInt` conversion code generation and the runtime floating environment, including optimizer constraints imposed by `-frounding-math`.

## Risks
Rounding-mode bugs are easy to miss under default settings. This file is a guard against incorrect constant folding or helper selection under nondefault modes.

## Test/Build Signals
Runtime signal. Any mode-specific mismatch triggers `__builtin_abort()`.
