# Research: sources/bpf-next/arch/openrisc/include/asm/mmu_context.h

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/mmu_context.h`
Purpose: OpenRISC MMU-context interface declarations. Important items are `init_new_context()`, `destroy_context()`, `switch_mm()`, `activate_mm(prev,next)`, and `current_pgd[]`; it includes generic MMU hooks/context helpers. Integration role: scheduler/MM bridge to arch page-table/TLB state.
