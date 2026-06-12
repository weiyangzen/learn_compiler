# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-30.c

## Purpose
- Instantiates the second shared overflow test template for `_BitInt(19)`.
- Provides alternate builtin overflow coverage at the same narrow signed width used in `bitint-28.c`.

## Important APIs/Data Structures
- Includes `../../c-c++-common/torture/builtin-arith-overflow-12.h`
- `TESTS(_BitInt(19), (-262143wb - 1), 262143wb)`
- Generated test functions are invoked from `main` through macro re-expansion.

## Control Flow
- The included header expands test definitions before `main`.
- After redefining `T`, `main` expands `TESTS(...)` again to execute every generated case.

## Dependencies
- GNU C23 mode.
- Shared testsuite overflow template header.
- `target bitint`.

## Integration Points
- Companion adapter to `bitint-28.c`, but using a different common header variant.
- Intended to catch overflow builtin regressions that only appear in one template family.

## Risks
- Template-generated tests are opaque from the source alone, so diagnosing failures requires the included harness.
- Small-width edge conditions remain sensitive to off-by-one range handling.

## Test/Build Signals
- `dg-do run` with `-std=gnu23`.
- No local width guard beyond `target bitint`.
- Expensive optimization and LTO skip directives are present.
