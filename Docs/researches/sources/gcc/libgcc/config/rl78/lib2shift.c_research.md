# Research: sources/gcc/libgcc/config/rl78/lib2shift.c

## Purpose
Provides simple C implementations of left shift, arithmetic right shift, and clear-redundant-sign-bit helpers for RL78 integer runtime support.

## Important APIs/data structures
- Exports `__ashlsi3`, `__ashrsi3`, and `__clrsbhi2`.
- Uses local union wrapper `dd` to split a 32-bit integer into two 16-bit halves.
- Declares external `__clrsbsi2` for reuse in the 16-bit helper.

## Control flow
- `__ashlsi3` rejects out-of-range counts, optionally skips a whole 16-bit half, then iteratively shifts and carries bits from low to high half.
- `__ashrsi3` iteratively shifts signed high-half state into the low half to preserve sign extension.
- `__clrsbhi2` special-cases zero and otherwise forwards to the 32-bit helper with an offset adjustment.

## Dependencies
- Relies on GCC mode attributes for exact-width integer typedefs.
- Calls external `__clrsbsi2`.

## Integration points
- Used when GCC needs software implementations of 32-bit shifts or `clrsb` on RL78.

## Risks
- Negative shift counts are passed through unchanged, matching libgcc convention but not standard C operator behavior.
- Shift loops are simple but potentially slow for large counts on a small MCU.

## Test/build signals
- Should compile as plain C without target-specific assembly dependencies.
- Tests should emphasize counts `-1`, `0`, `15`, `16`, `31`, and `32`, plus negative inputs for `__ashrsi3`.

