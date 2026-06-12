# Research: sources/gcc/libgcc/config/rl78/fpmath-sf.S

## Purpose
Implements RL78 software single-precision arithmetic for `___addsf3`, `___subsf3`, `___mulsf3`, and `___divsf3`, plus packing and unpacking helpers.

## Important APIs/data structures
- Exported helpers are `__int_isinf`, `_int_unpack_sf`, `__rl78_int_pack_a_r8`, `___addsf3`, `___subsf3`, `___mulsf3`, and `___divsf3`.
- The file uses a six-byte unpacked representation with sign, unbiased exponent, and expanded fraction fields named `A_*` and `B_*`.
- It relies on raw RL78 registers `r8`-`r15` for temporary wide products and quotients.

## Control flow
- `___subsf3` copies both operands to private stack space, flips the second sign bit, and tail-calls the add path.
- `___addsf3` handles NaN/infinity/zero fast paths, unpacks both operands, exponent-aligns the smaller mantissa, adds or subtracts according to sign, renormalizes, then repacks.
- `___mulsf3` and `___divsf3` perform special-case classification first, unpack operands, delegate wide integer multiply/divide to `___muldi3` or `___divdi3`, adjust exponents, normalize, and repack.

## Dependencies
- Includes `vregs.h`.
- Reuses `__int_isnan` and `__int_iszero` semantics provided by `fpbit-sf.S`.
- Depends on external libgcc integer helpers `___muldi3` and `___divdi3`.

## Integration points
- Supplies the core RL78 soft-float arithmetic ABI used by GCC-generated code when no hardware `SFmode` arithmetic exists.
- The unpack/pack helpers form the bridge between IEEE-754 byte layout and the integer-domain algorithms used internally.

## Risks
- Arithmetic correctness depends on careful normalization and rounding-bit handling in `__rl78_int_pack_a_r8`.
- Division and multiplication assume the external 64-bit integer helpers obey the expected register conventions.
- Special-case returns for `0`, `inf`, and `NaN` are hand-coded and easy to regress if register packing changes.

## Test/build signals
- Built only for RL78 libgcc soft-float configurations.
- High-signal tests cover cancellation in addition/subtraction, sign propagation, zero/infinity edge cases, and precision loss around normalization boundaries.

