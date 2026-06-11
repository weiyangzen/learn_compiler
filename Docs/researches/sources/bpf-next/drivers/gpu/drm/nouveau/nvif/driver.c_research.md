# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvif/driver.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/driver.c`
Purpose: initializes the NVIF driver backend and then creates the root client. Important symbols: `nvif_driver_init`, hardcoded `nvif_driver_nvkm`. Dependencies/integration: entry point that binds the front-end NVIF object model to the NVKM backend implementation. Risks/study notes: no dynamic backend selection is visible.
