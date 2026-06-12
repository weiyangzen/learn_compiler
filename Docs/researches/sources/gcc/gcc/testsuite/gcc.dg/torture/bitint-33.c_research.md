# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-33.c

## Purpose
- Instantiates the first shared overflow harness for signed `_BitInt(192)`.
- Verifies that overflow-aware arithmetic builtins work correctly at a large multiword width.

## Important APIs/Data Structures
- Includes `../../c-c++-common/torture/builtin-arith-overflow-1.h`
- `TESTS(_BitInt(192), (-3138550867693340381917894711603833208051177722232017256447wb - 1), 3138550867693340381917894711603833208051177722232017256447wb)`
- Generated test functions are called from `main`.

## Control Flow
- Test bodies are created by macro expansion when the 192-bit width is available.
- `main` executes them by reusing the same `TESTS(...)` macro after redefining `T`.

## Dependencies
- `__BITINT_MAXWIDTH__ >= 192`
- GNU C23 mode
- Shared overflow template header

## Integration Points
- Provides 192-bit coverage for the common overflow builtin suite used across the bitint tests.
- Aligns with other files that use 192-bit widths for conversions and arithmetic.

## Risks
- Signed boundary constants are extremely large, so constant parsing and range bookkeeping must stay exact.
- Template-generated tests may depend on promotion rules that differ for `_BitInt` versus native integers.

## Test/Build Signals
- Runtime GCC testsuite case with `target bitint`.
- Uses `-std=gnu23`.
- Expensive optimization and LTO configurations may be skipped.
