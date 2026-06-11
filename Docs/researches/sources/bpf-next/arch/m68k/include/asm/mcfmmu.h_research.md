# Research: sources/bpf-next/arch/m68k/include/asm/mcfmmu.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/mcfmmu.h`
Purpose: ColdFire v4e MMU register map, bit definitions, and raw accessors. Key symbols: fixed `MMUBASE`, `MMUCR/MMUOR/MMUSR/MMUAR/MMUTR/MMUDR`, `mmu_read()/mmu_write()`, early MMU/TLB externs. Integration/risk/study: this is the hardware contract consumed by ColdFire paging/TLB code; `mmu_write()` inserts a `nop`, suggesting ordering sensitivity.
