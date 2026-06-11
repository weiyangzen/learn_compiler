# Research: sources/bpf-next/arch/arc/include/asm/mmu.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/mmu.h`
Wraps `mm_context_t` as per-CPU ASID array and declares `do_tlb_overlap_fault`, then includes `mmu-arcv2.h`. It is the public MMU context type header. No algorithmic logic beyond type definition.
