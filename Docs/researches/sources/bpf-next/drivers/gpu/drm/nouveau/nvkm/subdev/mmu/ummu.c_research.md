# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/ummu.c

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mmu/ummu.c`
Purpose/role: user-facing MMU root object exposing heap/type/kind queries and child classes for memory/VMM creation. Important symbols: `nvkm_ummu_{sclass,heap,type,kind,mthd,new}`, `nvkm_object_func nvkm_ummu`. Dependencies: `umem.h`, `uvmm.h`, NVIF `if0008.h`, MMU type/heap arrays populated in `base.c`. Risks/study notes: this is the discovery/API bridge; output counts and flags are derived from runtime backend capability setup.
