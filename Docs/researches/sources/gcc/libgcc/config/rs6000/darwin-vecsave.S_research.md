# Research: sources/gcc/libgcc/config/rs6000/darwin-vecsave.S

## Purpose
Provides Darwin PowerPC save/restore helpers for callee-saved Altivec registers and VRSAVE handoff.

## Important APIs/data structures
- Exports private `saveVEC`, `restVEC`, `saveVEC_vr11`, and `restVEC_vr10`.
- Uses machine directives keyed on 32-bit versus 64-bit mode.

## Control flow
- `saveVEC` and `restVEC` spill/fill `v20`-`v31` using indexed vector loads/stores.
- `saveVEC_vr11` additionally returns the old `VRSAVE` value in `r11`.
- `restVEC_vr10` restores `VRSAVE` from `r10` after reloading the vector registers.

## Dependencies
- Requires Altivec support and Darwin PowerPC assembler acceptance of the selected `.machine`.

## Integration points
- Used by EH save-world code and by compiler-generated vector spill/fill sequences.

## Risks
- Like the other Darwin helpers, internal offset layout is externally consumed.
- `VRSAVE` handling must match callers exactly.

## Test/build signals
- Vector-using functions and EH paths on Altivec-capable Darwin systems provide the strongest validation.

