# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvif/disp.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/disp.c`
Purpose: constructs NVIF display objects by probing supported display classes and exposing connector/output/head masks. Important symbols: `nvif_disp_ctor/dtor`, static `disps[]` class table. Dependencies/integration: chooses hardware class with `nvif_sclass()` and stores masks returned from the ABI. Risks/study notes: support matrix is compile-time encoded here; failures before ctor leave `disp->object.client = NULL`.
