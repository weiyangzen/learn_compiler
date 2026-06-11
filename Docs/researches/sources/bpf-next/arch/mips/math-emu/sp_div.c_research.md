# Research: sources/bpf-next/arch/mips/math-emu/sp_div.c

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/sp_div.c`
- Purpose: single-precision division via manual restoring division on normalized mantissas.
- Important symbols: `ieee754sp_div()`.
- Dependencies/integration: full class-case table, `SPDNORM*`, then bit-by-bit quotient accumulation into `rm`, finalized via `ieee754sp_format()`.
- Risks: division loop is simple but slow; correctness depends on sticky remainder propagation. Zero/Inf invalid and divide-by-zero exceptions are explicitly raised.
- Study notes: `rm` is normalized after the quotient loop rather than during it.
