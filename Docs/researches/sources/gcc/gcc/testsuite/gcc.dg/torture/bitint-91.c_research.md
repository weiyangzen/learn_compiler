# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-91.c

## Purpose
Exercises `__builtin_add_overflow` and `__builtin_sub_overflow` on signed and unsigned `_BitInt` operands, including cases where 1025-bit inputs are stored into 513-bit destinations. The focus is overflow-lowering rather than ordinary arithmetic.

## Important APIs/Data Structures
Signed globals `a` through `d` and unsigned globals `e` through `h` are the destination objects. `f1`/`f2` handle 513-bit signed and unsigned inputs; `f3`/`f4` repeat the same pattern for 1025-bit inputs. Each helper accumulates the builtin return values into a local `bool res` and runs `BEXTC` on every destination.

## Control Flow
`main` gates execution by width, poisons the destination globals with alternating bytes, and invokes the four helper functions with large constant operands. The helper functions issue two add-overflow and two sub-overflow operations each, storing the narrowed result into the global slots and returning whether any call overflowed. The caller intentionally ignores the returned `bool`.

## Dependencies
The test depends on `_BitInt`, `__BITINT_MAXWIDTH__`, `__builtin_add_overflow`, `__builtin_sub_overflow`, `__builtin_memset`, and `../bitintext.h`. DejaGnu runs it as a C23 runtime test.

## Integration Points
This file probes the compiler path that combines builtin overflow detection with wide integer conversion into smaller `_BitInt` lvalues. It also relies on `bitintext.h` to validate representation details after stores.

## Risks
The returned overflow flags are not explicitly checked in `main`, so the strongest local oracle is the destination-object validation done by `BEXTC`. Regressions in overflow detection, truncation width, or sign extension can still pass unnoticed if they only affect the ignored `bool`.

## Test/Build Signals
`dg-do run` means the case must execute cleanly on bitint-capable targets. Separate width guards for 513 and 1025 bits allow partial coverage on targets that implement only the smaller mode.
