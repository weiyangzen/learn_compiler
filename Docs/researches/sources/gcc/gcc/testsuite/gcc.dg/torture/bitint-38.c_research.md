# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-38.c

## Purpose
- Drives a common arithmetic-overflow template with a hand-written matrix of mixed `_BitInt` and native integer type combinations.
- Covers add, subtract, and multiply cases where operand and result widths differ substantially.

## Important APIs/Data Structures
- Includes `../../c-c++-common/torture/builtin-arith-overflow.h`
- `WTYPE` selects `__int128` when available, otherwise `long long int`.
- Local `TESTS` macro lists cases `100` through `124` with explicit operand types, values, operation kind, and expected overflow flag.

## Control Flow
- The included header consumes the `T(...)` invocations in `TESTS` to generate concrete test functions.
- `main` redefines `T` to call each generated function and expands `TESTS`.

## Dependencies
- `__BITINT_MAXWIDTH__ >= 575`
- GNU C23 mode
- Shared overflow harness header

## Integration Points
- This file is a curated adapter layer for the shared builtin-overflow framework.
- It specifically checks cross-type interactions between `_BitInt` widths and native integer categories.

## Risks
- Mixed signedness and mixed-width result types are prime territory for incorrect promotion or overflow classification.
- Because the implementation lives in the included harness, diagnosing failures requires combining this case table with the shared header logic.

## Test/Build Signals
- Runtime test for `target bitint`.
- Uses `-std=gnu23`.
- Expensive optimization and LTO runs may be skipped.
