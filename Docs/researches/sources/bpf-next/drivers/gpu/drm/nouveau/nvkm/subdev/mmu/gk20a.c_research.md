# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gk20a.c

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/gk20a.c`
Purpose/role: GK20A MMU descriptor for Tegra, exposing only user mapping (`umap`) and a Tegra-specific VMM constructor. Important symbols: `gk20a_mmu` table, `gk20a_mmu_new()`. Dependencies: `gf100_mem_map`, `gk20a_vmm_new`, `gf100_mmu_kind`. Risks/study notes: no `vram` allocator hook is supplied in `.mem`, so allocation capabilities differ from desktop GF100-style backends.
