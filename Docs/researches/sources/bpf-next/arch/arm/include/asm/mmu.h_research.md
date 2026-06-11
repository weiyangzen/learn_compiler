# Research: sources/bpf-next/arch/arm/include/asm/mmu.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/mmu.h`
Purpose: defines `mm_context_t`, the architecture-private per-mm context. Key symbols/config: MMU build stores ASID or `switch_pending`, `vmalloc_seq`, sigpage/VDSO/FDPIC fields; nommu build stores `end_brk` and FDPIC maps; `ASID_BITS`, `ASID_MASK`, `ASID(mm)` expose ASID packing. Dependencies/integration: consumed by scheduler/MM context-switch code. Risks/study notes: ASID handling and the dual MMU/nommu layout are core to context-switch correctness.
