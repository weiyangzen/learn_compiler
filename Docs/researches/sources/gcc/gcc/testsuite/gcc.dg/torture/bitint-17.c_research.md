# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-17.c

## Purpose
- Checks that control-flow selection of large `_BitInt` constants works correctly.
- Ensures GCC can materialize wide constants in an `if`/`else if` chain for 192-bit and 575-bit results.

## Important APIs/Data Structures
- `test192(int a, int b, int c, int d, int e, int f, int g)`
- `test575(int a, int b, int c, int d, int e, int f, int g)`
- Wide return values are the only data structure of interest.

## Control Flow
- Each helper walks a priority-ordered `if`/`else if` chain and assigns one literal to `r`.
- `main` calls each helper with one flag set at a time, then once with all flags clear to reach the final branch.
- Any unexpected return value triggers `__builtin_abort()`.

## Dependencies
- `_BitInt` support at 192 and 575 bits.
- `noipa` keeps the constant-materialization path explicit.

## Integration Points
- Pure runtime correctness test for front-end parsing and backend constant emission.
- Useful for branches that choose among literals larger than machine word size.

## Risks
- Constant truncation or sign-extension errors would show up only on particular branches.
- Backend optimization could incorrectly merge or fold branches returning large immediates.

## Test/Build Signals
- GCC torture runtime test with `target bitint`.
- Built as C23 with pedantic diagnostics enabled.
- Expensive-run skips apply to selected optimization and LTO configurations.
