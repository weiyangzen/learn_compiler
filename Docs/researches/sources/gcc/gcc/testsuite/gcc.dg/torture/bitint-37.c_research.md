# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-37.c

## Purpose
- Applies `builtin-arith-overflow-12.h` to signed `_BitInt(575)`.
- Completes the second shared overflow harness coverage for the largest width in this file set.

## Important APIs/Data Structures
- Includes `../../c-c++-common/torture/builtin-arith-overflow-12.h`
- `TESTS(_BitInt(575), (-61832600368276133515125630254911797508782837275302959978515764023224306276632966792579100265310761247399417856504034834837841258576687802491886538775473291979151693037174783wb - 1), 61832600368276133515125630254911797508782837275302959978515764023224306276632966792579100265310761247399417856504034834837841258576687802491886538775473291979151693037174783wb)`
- Macro-expanded test functions are the operational core.

## Control Flow
- The include emits tests when 575-bit support exists.
- `main` re-expands the same macro list after redefining `T` so each generated function executes.

## Dependencies
- `__BITINT_MAXWIDTH__ >= 575`
- GNU C23 mode
- Shared overflow template header

## Integration Points
- Complements `bitint-34.c` by testing the alternate overflow harness at 575 bits.
- Valuable for multiword backends where only one builtin expansion path may be broken.

## Risks
- Very large signed boundaries stress constant folding and overflow classification.
- Shared-header indirection means local source changes are minimal but failures can still be complex.

## Test/Build Signals
- Runtime GCC testsuite case on `target bitint`.
- Uses `-std=gnu23`.
- Expensive optimization and LTO variants may be skipped.
