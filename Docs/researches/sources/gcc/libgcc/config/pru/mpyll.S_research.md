# Research: sources/gcc/libgcc/config/pru/mpyll.S

## Purpose
This assembly routine implements the PRU ABI 64-bit multiply helper `__pruabi_mpyll`, producing the low 64 bits of a 64x64 product.

## Important APIs/Data Structures
- Exported symbol `__pruabi_mpyll`.
- Uses PRU argument/return registers directly (`r14`-`r17`, `r26`-`r29`, etc.).
- Includes `pru-asm.h` for symbol and function annotation macros.

## Control Flow
- Follows the algebra in the comment: computes `al*bl`, `ah*bl`, and `al*bh`, while discarding the overflowing `ah*bh` term.
- Uses `xin` instructions to trigger PRU hardware multiply results into register windows.
- Accumulates cross terms into the high half and final low-half carry chain, then returns.

## Dependencies
- Depends on PRU assembler conventions and multiply-result transfer semantics of `xin`.
- Uses `pru-asm.h` for symbol decoration.

## Integration Points
- ABI-visible multiply helper for 64-bit integer multiplication on PRU.
- Complements the pure-C software multiply templates in `softmpyi.c` and `softmpyll.c`.

## Risks
- Very register-layout dependent; any misunderstanding of operand placement or `xin` side effects would corrupt the product.
- Only the low 64 bits are preserved by design.

## Test/Build Signals
- Important tests include cross-term-heavy inputs, zero/one cases, and values that exercise carry propagation between low and high halves.
