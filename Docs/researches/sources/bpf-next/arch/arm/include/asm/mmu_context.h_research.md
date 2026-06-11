# Research: sources/bpf-next/arch/arm/include/asm/mmu_context.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/mmu_context.h`
Purpose: ARM MM context-switch glue around ASIDs, vmalloc synchronization, and cache/TLB side effects. Key symbols/config: `check_vmalloc_seq()`, `check_and_switch_context()`, `init_new_context()`, optional A15 erratum helper, deferred `finish_arch_post_lock_switch()` for non-ASID CPUs, `switch_mm()`, and `enter_lazy_tlb()`. Dependencies/integration: depends on cache type helpers, `cpu_switch_mm()`, cpumasks, preemption control, and generic mm hooks. Risks/study notes: non-ASID path intentionally defers `cpu_switch_mm()` with IRQs disabled to avoid long latencies; `switch_mm()` also couples icache invalidation to thread migration on broadcast-deficient CPUs.
