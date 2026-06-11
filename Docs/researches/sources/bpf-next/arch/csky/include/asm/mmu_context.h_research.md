# Research: sources/bpf-next/arch/csky/include/asm/mmu_context.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/mmu_context.h`
- Purpose: MM context-switch helpers.
- Key symbols: `ASID_MASK`, `cpu_asid(mm)`, `init_new_context()`, `switch_mm()`, `check_and_switch_context()`.
- Dependencies/integration: uses `abi/ckmmu.h`, cacheflush/tlbflush, `mm_context_t`, and scheduler/MM core.
- Risks: `switch_mm()` both updates ASID context and programs page tables; ordering with `flush_icache_deferred()` matters.
- Study notes: concise bridge between generic MM and arch ASID/MMU machinery.
