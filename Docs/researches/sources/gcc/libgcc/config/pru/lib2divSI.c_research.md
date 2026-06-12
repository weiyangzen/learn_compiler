# Research: sources/gcc/libgcc/config/pru/lib2divSI.c

## Purpose
This file instantiates 32-bit PRU division/modulo helpers and remaps them to the PRU ABI symbol names expected by consumers.

## Important APIs/Data Structures
- PRU ABI renames:
  - `__gnu_divsi3 -> __pruabi_divi`
  - `__gnu_modsi3 -> __pruabi_remi`
  - `__gnu_udivsi3 -> __pruabi_divu`
  - `__gnu_umodsi3 -> __pruabi_remu`
- Template parameters:
  - `UINT_TYPE uint32_type`
  - `SINT_TYPE sint32_type`
  - `BITS_MINUS_1 31`
  - `NAME_MODE si`

## Control Flow
- Like the smaller-mode wrappers, this file delegates the full algorithm to `pru-divmod.h`.

## Dependencies
- Depends on `pru-divmod.h` and on the PRU ABI rename expectations.

## Integration Points
- Important bridge between generic libgcc helper names and PRU ELF ABI names for 32-bit divide/remainder.

## Risks
- Symbol renaming is part of the ABI surface; incorrect names would break linkage even if the algorithm stayed correct.

## Test/Build Signals
- Build should confirm exported symbol names match the PRU ABI.
- Runtime tests should cover 32-bit signed/unsigned divide/mod behavior.
