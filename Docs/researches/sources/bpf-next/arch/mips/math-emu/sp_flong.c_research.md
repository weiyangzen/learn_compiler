# Research: sources/bpf-next/arch/mips/math-emu/sp_flong.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/sp_flong.c`
- Purpose: converts 64-bit signed integer to single precision.
- Important symbols: `ieee754sp_flong()`.
- Dependencies/integration: same algorithmic shape as `sp_fint.c`, but with `u64 xm`.
- Risks: note the `1ULL << 63` special case for `S64_MIN`. Large integers lose precision through repeated sticky right shifts before final formatting.
- Study notes: this is also reused indirectly by `sp_rint.c`.
