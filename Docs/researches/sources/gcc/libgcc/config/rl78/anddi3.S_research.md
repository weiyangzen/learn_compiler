# Research: sources/gcc/libgcc/config/rl78/anddi3.S

## Purpose
This file implements 64-bit bitwise AND for RL78.

## Important APIs/Data Structures
- Exported function `___anddi3`.
- Operates byte-by-byte across stack arguments and returns in `r8`-`r15`.

## Control Flow
- Loads each corresponding byte of the two 64-bit operands from the stack, performs `and`, and stores the result into the corresponding return register byte.

## Dependencies
- Depends on `vregs.h` and RL78 calling convention.

## Integration Points
- Used when GCC lowers DImode bitwise AND to a libgcc helper.

## Risks
- Very simple, but stack-offset mistakes would corrupt lanes independently.

## Test/Build Signals
- Basic bitmask tests across all byte lanes are sufficient.
