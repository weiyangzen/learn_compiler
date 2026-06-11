# Research: sources/bpf-next/arch/s390/include/asm/kmsan.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/kmsan.h`
s390 KMSAN hooks for lowcore-aware metadata lookup and safe `virt_addr_valid()` probing. `arch_kmsan_get_meta_or_null()` special-cases lowcore addresses because multiple lowcores share one struct-page view and adjusts via `lowcore_ptr[raw_smp_processor_id()]`; `kmsan_virt_addr_valid()` disables preemption to avoid RCU/scheduler recursion. Integration is with lowcore, KMSAN metadata, and MM validation; primary risk is recursion/aliasing around lowcore and deliberately weakened scheduling guarantees under instrumentation.
