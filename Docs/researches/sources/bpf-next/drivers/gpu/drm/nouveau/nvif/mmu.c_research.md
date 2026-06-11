# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvif/mmu.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/mmu.c`
Purpose: discovers MMU heaps, memory types, and kind tables from the backend. Important symbols: `nvif_mmu_ctor/dtor`, `nvif_mmu_type` consumers implied by populated arrays. Dependencies/integration: foundational for higher memory/VMM code, choosing memory classes and capabilities such as coherent/mappable/host/vram. Risks/study notes: partial-construction cleanup is centralized in `nvif_mmu_dtor`; note the C assignment-in-condition style in allocation checks.
