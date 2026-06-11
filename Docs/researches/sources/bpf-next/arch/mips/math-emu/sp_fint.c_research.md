# Research: sources/bpf-next/arch/mips/math-emu/sp_fint.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/sp_fint.c`
- Purpose: converts 32-bit signed integer to single precision.
- Important symbols: `ieee754sp_fint()`.
- Dependencies/integration: fast-paths `0`, `±1`, `±10` using prebuilt constants; general path normalizes integer magnitude and delegates rounding/packing to `ieee754sp_format()`.
- Risks: special handling for `INT_MIN` avoids overflow on negation. Uses gradual right-shift with sticky behavior when magnitude exceeds representable mantissa width.
- Study notes: exponent starts at `SP_FBITS + 3` because intermediates are kept in GRS-extended format.
