# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/umem.h

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/umem.h`
Purpose/role: private definition of `struct nvkm_umem`. Important symbols: stores MMU pointer, type bits, mappability flags, backing `nvkm_memory`, per-client list node, and either BAR VMA or host map pointer. Dependencies: `core/object.h`, `mem.h`. Risks/study notes: unioned `bar/map` field mirrors dual mapping modes exposed by `umem.c`.
