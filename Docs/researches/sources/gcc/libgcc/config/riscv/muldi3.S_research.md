# Research: sources/gcc/libgcc/config/riscv/muldi3.S

## Purpose
This file implements a simple software integer multiply helper for RISC-V assembly.

## Important APIs/Data Structures
- `__muldi3` and, on RV32 via aliasing, the corresponding 32-bit helper name.
- Uses `riscv-asm.h` function macros.

## Control Flow
- Initializes the accumulator to zero.
- Repeatedly tests the low bit of the multiplier, conditionally adds the multiplicand, right-shifts the multiplier, and left-shifts the multiplicand until the multiplier becomes zero.
- On RV32, the `__muldi3` name aliases the 32-bit implementation relationship described in comments.

## Dependencies
- Depends on `riscv-asm.h` and standard register calling conventions.

## Integration Points
- Core libgcc helper when hardware multiply is unavailable or a canonical runtime routine is required.

## Risks
- Simple shift-add multiply is correct but slow relative to hardware multiply.
- Behavior preserves only the natural word-size result of the helper signature.

## Test/Build Signals
- Important tests include zero, one, odd/even multipliers, and overflow-wrap behavior.
