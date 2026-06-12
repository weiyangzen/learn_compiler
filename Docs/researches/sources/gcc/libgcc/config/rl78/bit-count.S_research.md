# Research: sources/gcc/libgcc/config/rl78/bit-count.S

## Purpose
This file implements RL78 assembly helpers for count-leading-zeros, count-trailing-zeros, find-first-set, parity, and popcount across 16-bit and 32-bit values.

## Important APIs/Data Structures
- Exported helpers:
  - `___clzhi2`, `___clzsi2`
  - `___ctzhi2`, `___ctzsi2`
  - `___ffshi2`, `___ffssi2`
  - `___parityhi2`, `___paritysi2`
  - `___popcounthi2`, `___popcountsi2`
- Internal shared labels:
  - `__clzhi2_internal`
  - `__ctzhi2_internal`
  - `__ffshi2_internal`
  - `___parityqi_internal`
  - `___popcountqi_internal`

## Control Flow
- CLZ/CTZ helpers loop shifting left or right until a carry appears, counting iterations in `e`.
- 32-bit variants first inspect one halfword and then either reuse the 16-bit internal helper or add 16 to the result from the other half.
- FFS returns zero for an all-zero input and otherwise counts from one.
- Parity XORs all relevant bits into the carry flag and returns `0` or `1`.
- Popcount iterates bytewise from the stack, then bitwise within each byte, accumulating the count.

## Dependencies
- Depends on `vregs.h` and exact RL78 register/flag behavior.

## Integration Points
- Provides libgcc bit-manipulation runtime helpers for RL78 code generation.

## Risks
- Internal entry points are shared across public functions, so changing one loop affects several helpers.
- Return conventions differ subtly between CLZ/CTZ/FFS and must stay ABI-consistent.

## Test/Build Signals
- Validation should cover zero inputs, single-bit positions across the whole word, parity of alternating masks, and full popcount ranges.
