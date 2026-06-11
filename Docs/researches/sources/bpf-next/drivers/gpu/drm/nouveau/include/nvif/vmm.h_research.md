# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/vmm.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/vmm.h`
NVIF-side virtual memory manager API. `struct nvif_vmm` describes supported page kinds and managed address range; `nvif_vma` is a simple allocated span; calls cover constructor/destructor, allocation (`get/put`), mapping, and raw operations. It depends on `nvif_object` and opaque MMU/memory types, acting as the user/client-side counterpart to NVKM MMU/VMM code. Risk areas are page-type selection, sparse/raw semantics, and lifetime pairing of get/map/put.
