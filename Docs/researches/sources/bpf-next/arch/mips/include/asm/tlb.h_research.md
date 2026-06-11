# Research: sources/bpf-next/arch/mips/include/asm/tlb.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/tlb.h`
- Small TLB helper header defining unique `EntryHi` generators and wired-entry counting.
- Key symbols: `UNIQUE_ENTRYHI`, `UNIQUE_GUEST_ENTRYHI`, `num_wired_entries()`, with R6 masking of `read_c0_wired()`.
- Study note: integration is via inclusion of `asm-generic/tlb.h`; these helpers feed low-level TLB refill/flush code.
