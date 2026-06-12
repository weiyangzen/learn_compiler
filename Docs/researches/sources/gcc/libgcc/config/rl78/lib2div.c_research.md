# Research: sources/gcc/libgcc/config/rl78/lib2div.c

## Purpose
Instantiates selected generic libgcc bit-counting and bit-scan routines for RL78 with a 16-bit word configuration.

## Important APIs/data structures
- Defines `LIBGCC2_UNITS_PER_WORD 2` and enables `L_clzsi2`, `L_ctzsi2`, `L_ffssi2`, `L_paritysi2`, and `L_popcountsi2`.
- Uses token-pasting macros `C3B` and `C3` before including `libgcc2.c`.

## Control flow
- This file has no standalone algorithm body; it configures preprocessor symbols and pulls the implementations from `libgcc2.c`.

## Dependencies
- Depends entirely on the generic `libgcc2.c` implementation.
- The 16-bit word-size define adapts the generic code to RL78 ABI expectations.

## Integration points
- Produces RL78-targeted libgcc builtins for count-leading-zero, count-trailing-zero, find-first-set, parity, and population count on `SI` values.

## Risks
- Behavior is inherited from `libgcc2.c`; the local risk is mainly misconfiguration of word size or enabled feature macros.

## Test/build signals
- Build signal is successful preprocessing/compilation of `libgcc2.c` under the RL78 configuration.
- Runtime validation should exercise each emitted builtin on boundary values such as `0`, `1`, top bit only, and all bits set.

