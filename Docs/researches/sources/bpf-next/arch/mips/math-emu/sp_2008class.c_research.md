# Research: sources/bpf-next/arch/mips/math-emu/sp_2008class.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/sp_2008class.c`
- Purpose: implements IEEE 754-2008 `CLASS.f` for single precision, returning a 10-bit class bitmap.
- Important symbols: `ieee754sp_2008class()`.
- Dependencies/integration: uses `EXPLODEXSP` classification and `pr_err()` for unexpected classes.
- Risks: return encoding is positional and caller-dependent; any class enum drift would silently break results. Unknown class paths only log and return `0`.
- Study notes: sign selects whether the negative-class or positive-class half of the bitmap is shifted in.
