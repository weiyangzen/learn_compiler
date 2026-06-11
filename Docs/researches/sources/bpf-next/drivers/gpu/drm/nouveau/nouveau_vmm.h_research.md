# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_vmm.h

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_vmm.h`
Purpose: declares classic VMA/VMM structures. Important symbols: `struct nouveau_vma` with `addr/mem/fence`, and `struct nouveau_vmm` with `nvif_vmm` plus optional `svmm`. Dependencies/integration: shared by fence and BO mapping code. Risks/study notes: no explicit locking is defined here; callers provide synchronization.
