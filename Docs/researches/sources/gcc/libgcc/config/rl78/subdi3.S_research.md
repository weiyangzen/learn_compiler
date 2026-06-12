# Research: sources/gcc/libgcc/config/rl78/subdi3.S

## Purpose
Implements 64-bit subtraction on RL78 using a mix of 16-bit and 8-bit subtract-with-carry operations.

## Important APIs/data structures
- Exports `___subdi3`.
- Uses `hl` for stack-relative addressing and returns the 64-bit result in `r8`-`r15`.

## Control flow
- Subtracts the low 16-bit word directly with `subw`.
- Processes middle bytes with `subc` because RL78 lacks a 16-bit subtract-with-carry instruction.
- Applies any pending borrow before subtracting the top 16-bit word.

## Dependencies
- Includes `vregs.h`.

## Integration points
- Fills the libgcc ABI slot for 64-bit subtraction on a 16-bit MCU backend.

## Risks
- Borrow propagation is manual across byte and word boundaries; small edits could break multiword arithmetic silently.

## Test/build signals
- Tests should exercise borrow chains across every byte boundary, including `0 - 1`, mixed middle-byte borrows, and no-borrow cases.

