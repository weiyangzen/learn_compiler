# Research: sources/bpf-next/include/asm-generic/mmu_context.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/mmu_context.h`
- Purpose: generic no-op MMU context-switch hooks.
- Key symbols: `enter_lazy_tlb`, `init_new_context`, `destroy_context`, `activate_mm`, `deactivate_mm`; `activate_mm` defaults to `switch_mm(prev_mm, next_mm, current)`.
- Dependencies/integration: used by scheduler and exec/mm teardown.
- Risks/study notes: correctness depends on `switch_mm()` existing; MMU arches typically override multiple hooks.
