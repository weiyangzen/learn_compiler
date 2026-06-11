# Research: sources/bpf-next/arch/powerpc/boot/pq2.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/pq2.c`
Purpose: PowerQUICC II clock derivation and DT clock fixups. Key symbols: `pq2_corecnf_map`, `pq2_get_clocks()`, `pq2_set_clocks()`, `pq2_fixup_clocks()`, `PQ2_SCCR`, `PQ2_SCMR`. Dependencies: IMMR discovery, MMIO, DT ops. Role: converts hardware PLL/bus divider state into system/core/timebase/BRG frequencies and writes them into the DT. Risks/study: unsupported `corecnf` mappings can force fallback or failure, and all math assumes the documented register encodings.
