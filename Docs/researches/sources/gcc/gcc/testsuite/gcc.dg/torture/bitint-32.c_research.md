# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-32.c

## Purpose
- Instantiates `builtin-arith-overflow-1.h` for signed `_BitInt(135)`.
- Checks overflow builtin behavior at a larger width than the 19-bit and 119-bit variants.

## Important APIs/Data Structures
- Includes `../../c-c++-common/torture/builtin-arith-overflow-1.h`
- `TESTS(_BitInt(135), (-21778071482940061661655974875633165533183wb - 1), 21778071482940061661655974875633165533183wb)`
- Macro `U(s, op) op` participates in template expansion.

## Control Flow
- The include expands concrete tests for `_BitInt(135)`.
- `main` invokes the generated functions through the redefined `T` macro.

## Dependencies
- `__BITINT_MAXWIDTH__ >= 135`
- GNU C23 mode
- Shared overflow template header

## Integration Points
- Extends the same common overflow suite to a width used heavily elsewhere in the bitint torture set.
- Lets GCC compare overflow handling between scalar multiword widths and smaller custom sizes.

## Risks
- One-off mistakes around the signed minimum value are especially likely at 135 bits.
- Template-driven coverage hides exact operation mix from this source file alone.

## Test/Build Signals
- `dg-do run` for `target bitint`.
- Built under `-std=gnu23`.
- Expensive optimization and LTO skips are configured.
