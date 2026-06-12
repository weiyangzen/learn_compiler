# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-29.c

## Purpose
- Runs the shared arithmetic overflow template on signed `_BitInt(119)`.
- Extends the overflow builtin coverage from very small custom widths to a multiword-but-not-huge width.

## Important APIs/Data Structures
- Includes `../../c-c++-common/torture/builtin-arith-overflow-1.h`
- `TESTS(_BitInt(119), (-332306998946228968225951765070086143wb - 1), 332306998946228968225951765070086143wb)`
- Macro `U(s, op) op` is part of the template contract.

## Control Flow
- When `__BITINT_MAXWIDTH__ >= 119`, the include expands test functions for overflow-aware arithmetic.
- `main` invokes all generated tests through the redefined `T` macro.

## Dependencies
- Width guard at 119 bits.
- GNU C23 mode and the shared overflow header.

## Integration Points
- Adapter source connecting `_BitInt(119)` to the common overflow testsuite machinery.
- Useful for checking that medium-width signed overflow detection behaves the same as narrow and very wide cases.

## Risks
- Boundary constants are one step beyond the representable signed range, so min/max interpretation must be exact.
- Macro-generated tests can hide whether a failure comes from addition, subtraction, multiplication, or conversion.

## Test/Build Signals
- `dg-do run` with `target bitint`.
- Built under `-std=gnu23`.
- Expensive optimization and LTO skips are configured.
