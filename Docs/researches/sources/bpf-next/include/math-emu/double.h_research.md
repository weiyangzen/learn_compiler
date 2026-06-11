# Research: sources/bpf-next/include/math-emu/double.h

Source group: `group-003825-38f827e063e7`
Grouped report: `Docs/researches/groups/group-003825-38f827e063e7_research.md`

## `sources/bpf-next/include/math-emu/double.h`
- Purpose: IEEE-754 double-precision layout and helper macro layer for the kernel software floating-point emulator.
- Important symbols/config:
  Format constants: `_FP_FRACBITS_D = 53`, `_FP_EXPBITS_D = 11`, `_FP_EXPBIAS_D = 1023`, `_FP_EXPMAX_D = 2047`, plus qNaN/implicit/overflow bit macros.
  `union _FP_UNION_D` maps native `double` to sign/exponent/fraction bitfields, with separate definitions for `_FP_W_TYPE_SIZE < 64` and `>= 64`.
  Public macro surface includes `FP_UNPACK_*_D`, `FP_PACK_*_D`, arithmetic/comparison macros like `FP_ADD_D`, `FP_DIV_D`, `FP_CMP_D`, and int conversion helpers.
- Dependencies: extensive reliance on surrounding math-emu infrastructure not shown here: `_FP_W_TYPE`, `_FP_W_TYPE_SIZE`, `_FP_DECL`, `_FP_UNPACK_CANONICAL`, `_FP_ADD`, `_FP_DIV`, `_FP_TO_INT`, `FP_INHIBIT_RESULTS`, endianness macros, etc.
- Integration role: specializes the generic soft-float engine for `double`, selecting one-word or two-word fraction handling depending on machine word size.
- Risks:
  Heavy dependence on preexisting macro environment means inclusion order and target configuration matter.
  Bitfield layout is endianness-sensitive.
  Packing/unpacking through unions and packed bitfields is ABI-sensitive and hard to reason about without the rest of math-emu.
- Study notes: this file is a format adapter, not the arithmetic core. The key design choice is whether a double significand is represented in one host word or split across two.
