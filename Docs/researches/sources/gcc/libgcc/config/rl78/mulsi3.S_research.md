# Research: sources/gcc/libgcc/config/rl78/mulsi3.S

## Purpose
Implements RL78 software multiplication for 32-bit, 16-bit, and 8-bit integer operands.

## Important APIs/data structures
- Exports `___mulsi3`, `___mulhi3`, and `___mulqi3`.
- Uses different register-bank strategies for `__RL78_G10__` versus other RL78 variants.
- Internal labels such as `.Lmul_hisi_loop` and `.Lmul_hi` implement reusable shift-add kernels.

## Control flow
- `___mulsi3` decomposes the 32x32 multiply into partial products, fast-paths zero and `0xffff` cases, accumulates cross terms, then computes the low-half product with an iterative shift-add loop.
- `___mulhi3` and `___mulqi3` provide narrower multiply variants using the same basic repeated-shift accumulation pattern.
- The implementation switches register banks or preserved virtual registers depending on chip family.

## Dependencies
- Includes `vregs.h`.
- Depends on RL78 calling convention details and on variant-specific register availability.

## Integration points
- Supplies arithmetic builtins used when the compiler cannot emit native multiply instructions for the needed width.

## Risks
- The code is heavily tuned for RL78 register-bank behavior; variant-specific mistakes would show up only on certain chips.
- Fast paths for `0xffff` rely on two's-complement identities and are less self-evident than the generic loop.

## Test/build signals
- Build matrix should include both `__RL78_G10__` and non-G10 targets.
- Runtime tests should compare all three entry points against C multiplication for zero, one, max values, and mixed-sign bit patterns.

