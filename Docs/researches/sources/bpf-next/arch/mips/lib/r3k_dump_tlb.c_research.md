# Research: sources/bpf-next/arch/mips/lib/r3k_dump_tlb.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lib/r3k_dump_tlb.c`
Purpose: debug dump of R3000-style TLB contents.

Important symbols/configuration: `dump_tlb_regs()`, `dump_tlb_all()`, internal `dump_tlb()` using old `tlbr` path and R3K-specific entry bits.

Dependencies/integration: built for `CONFIG_CPU_R3000`; much simpler than the R4x00 dump path.

Risks: prints only live entries by matching ASID/global bits and skipping KSEG0-marked empties.

Study notes: contrasts nicely with the richer modern `dump_tlb.c`.
