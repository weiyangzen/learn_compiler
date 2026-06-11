# Research: sources/bpf-next/arch/arm64/include/asm/vmap_stack.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/vmap_stack.h`
Purpose: arm64 VMAP stack allocation helper with enforced alignment and tag reset.

Important symbols/configuration: `arch_alloc_vmap_stack()` calls `__vmalloc_node()` with `THREAD_ALIGN` and `THREADINFO_GFP`, then `kasan_reset_tag()`.

Dependencies/integration: ties stack allocation to KASAN/MTE tagging and uniform alignment required for overflow detection.

Risks/study notes: alignment is part of overflow-detection correctness, not just performance.
