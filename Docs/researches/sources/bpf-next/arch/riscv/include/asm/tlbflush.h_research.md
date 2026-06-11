# Research: sources/bpf-next/arch/riscv/include/asm/tlbflush.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/tlbflush.h`
Public TLB flush API and local SFENCE helpers. It defines local all/page/asid flush inlines, declares full/mm/range/kernel/THP flush routines, batched unmap hooks, and exports `tlb_flush_all_threshold`. Integration role is MMU shootdown control with errata-aware `ALT_SFENCE_*` paths; risk is ASID and remote-flush behavior correctness.
