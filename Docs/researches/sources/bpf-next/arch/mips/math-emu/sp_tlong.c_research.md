# Research: sources/bpf-next/arch/mips/math-emu/sp_tlong.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/sp_tlong.c`
- Purpose: converts single precision to 64-bit signed integer.
- Important symbols: `ieee754sp_tlong()`.
- Dependencies/integration: same pattern as `sp_tint.c`, but with 64-bit temp storage and `ieee754di_*` helpers.
- Risks: uses `COMPXDP` again for 64-bit `xm`. Exact `-2^63` is specially permitted; post-round overflow is trapped as invalid.
- Study notes: this is the 64-bit integer counterpart of `sp_tint.c`.
