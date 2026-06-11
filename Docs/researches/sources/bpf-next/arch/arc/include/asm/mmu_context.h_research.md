# Research: sources/bpf-next/arch/arc/include/asm/mmu_context.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/mmu_context.h`
Implements ARC ASID allocation and context switching. Key symbols are `MM_CTXT_*`, `asid_mm`, `asid_cpu`, `get_new_mmu_context`, `init_new_context`, `destroy_context`, and `switch_mm`; the design uses per-CPU 8-bit ASIDs plus generation bits to avoid global coordination. Dependencies include TLB flush helpers and `mmu_setup_*` functions. Risks are rollover handling, IRQ disabling around allocator state, and the intentionally aggregating `mm_cpumask` semantics.
