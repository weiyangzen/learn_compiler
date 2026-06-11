# Research: sources/bpf-next/arch/microblaze/include/asm/mmu_context_mm.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/mmu_context_mm.h`
Purpose: MicroBlaze MMU context allocator/switch logic. Important symbols are `CTX_TO_VSID`, `NO_CONTEXT/FIRST_CONTEXT/LAST_CONTEXT`, globals `context_map`, `next_mmu_context`, `nr_free_contexts`, `context_mm`, and inline `get_mmu_context`, `destroy_context`, `switch_mm`, `activate_mm`; dependency is `set_context()`. Risk centers on context stealing and bitmap management, but the code is conventional for small-ASID systems.
