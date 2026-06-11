# Research: sources/bpf-next/arch/mips/math-emu/ieee754sp.h

Source group: `group-000793-f5796ae65e7e`
Grouped report: `Docs/researches/groups/group-000793-f5796ae65e7e_research.md`

## `sources/bpf-next/arch/mips/math-emu/ieee754sp.h`
- Purpose: internal SP constants/macros and SP constructor.
- Important symbols: `SP_EBIAS`, `SP_EMIN`, `SP_EMAX`, `SP_HIDDEN_BIT`, `XSPSRS`, `XSPSRS64`, `SPDNORMx`, `buildsp()`.
- Dependencies/integration: included by all SP arithmetic/convert/classify files.
- Risks: shift macros encode sticky semantics and are foundational for correctness. `assert` is disabled here too.
- Study notes: `XSPSRS64` is especially relevant for fused multiply-add where intermediates widen to 64 bits.
