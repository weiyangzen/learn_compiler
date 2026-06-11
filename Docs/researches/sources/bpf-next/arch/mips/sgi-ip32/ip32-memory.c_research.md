# Research: sources/bpf-next/arch/mips/sgi-ip32/ip32-memory.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip32/ip32-memory.c`
- Purpose: memory-bank discovery for IP32 using CRIME bank-control registers.
- Key symbols: `prom_meminit()`.
- Dependencies/integration: calls `crime_init()` first, then iterates `crime->bank_ctrl[]`, translating banks above 256MB through `CRIME_HI_MEM_BASE`, and adds each bank to memblock.
- Risks/study notes: bank size is a coarse 32MB vs 128MB decision from a single control bit. The “bank != 0 && base == 0” rule means bank 0 is treated specially.
