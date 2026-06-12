# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-35.c

## Purpose
- Applies `builtin-arith-overflow-12.h` to signed `_BitInt(135)`.
- Complements `bitint-32.c` by running a second overflow harness variant at the same width.

## Important APIs/Data Structures
- Includes `../../c-c++-common/torture/builtin-arith-overflow-12.h`
- `TESTS(_BitInt(135), (-21778071482940061661655974875633165533183wb - 1), 21778071482940061661655974875633165533183wb)`
- Runtime work is carried by macro-expanded test functions.

## Control Flow
- The header generates test functions under the 135-bit width guard.
- `main` invokes every generated function by re-expanding `TESTS(...)` after redefining `T`.

## Dependencies
- `__BITINT_MAXWIDTH__ >= 135`
- GNU C23 mode
- Shared overflow template header

## Integration Points
- Companion adapter for 135-bit overflow testing under a different shared harness.
- Helps isolate regressions specific to one common overflow implementation path.

## Risks
- Failures may come from template internals rather than the small amount of local code.
- Signed minimum handling remains the most sensitive boundary.

## Test/Build Signals
- Runtime test for `target bitint`.
- Built with `-std=gnu23`.
- Expensive optimization and LTO skips are present.
