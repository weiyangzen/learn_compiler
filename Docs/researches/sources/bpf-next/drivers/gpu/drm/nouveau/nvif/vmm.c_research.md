# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvif/vmm.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/vmm.c`
Purpose: wraps VMM object creation and all high-level/raw VMM operations (`get/put/map/unmap/sparse`). Important symbols: `nvif_vmm_ctor/dtor`, `nvif_vmm_get/put/map/unmap`, and `nvif_vmm_raw_*`. Dependencies/integration: base layer for both legacy VMM, UVMM, and SVM PFN mapping paths. Risks/study notes: raw APIs expose exact address/size/page-shift semantics, so higher layers must validate alignment rigorously.
