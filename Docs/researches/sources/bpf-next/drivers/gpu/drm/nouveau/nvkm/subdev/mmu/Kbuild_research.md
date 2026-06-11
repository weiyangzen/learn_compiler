# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/Kbuild

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/Kbuild`
Purpose/role: build manifest for MMU, memory, VMM, and user-facing object layers across many generations. Important configuration: includes chipset MMU backends, `mem*`, `vmm*`, `umem`, `ummu`, and `uvmm`. Dependencies/integration: aggregates the full Nouveau MMU stack. Risks/study notes: split demonstrates architecture layers: hardware MMU backend, allocation/mapping helpers, virtual memory manager, and user object wrappers.
