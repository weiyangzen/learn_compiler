# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-31.c

## Purpose
- Applies the `builtin-arith-overflow-12.h` template to `_BitInt(119)`.
- Checks a medium-width signed overflow path distinct from the header used in `bitint-29.c`.

## Important APIs/Data Structures
- Includes `../../c-c++-common/torture/builtin-arith-overflow-12.h`
- `TESTS(_BitInt(119), (-332306998946228968225951765070086143wb - 1), 332306998946228968225951765070086143wb)`
- Macro-expanded test functions are the main interface.

## Control Flow
- Under the 119-bit width guard, the header generates tests at file scope.
- `main` re-expands `TESTS(...)` after redefining `T` to invoke each generated function.

## Dependencies
- `__BITINT_MAXWIDTH__ >= 119`
- GNU C23 mode
- Shared overflow template header

## Integration Points
- Adapter layer between `_BitInt(119)` and a common overflow regression harness.
- Helps compare behavior across two template variants on the same width range.

## Risks
- The key risk is incorrect signed boundary handling around the representable 119-bit range.
- Template indirection can make failures look local even when they originate in shared harness logic.

## Test/Build Signals
- Runtime test for `target bitint`.
- Uses `-std=gnu23`.
- Expensive optimization and LTO runs may be skipped.
