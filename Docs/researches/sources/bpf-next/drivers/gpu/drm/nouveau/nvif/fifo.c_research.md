# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvif/fifo.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/fifo.c`
Purpose: lazily queries runlist topology/engine masks from the device and maps engines to runlist bitmasks. Important symbols: `nvif_fifo_runlists`, `nvif_fifo_runlist`. Dependencies/integration: uses version-1 `NV_DEVICE_V0_INFO` trailing data queries. Risks/study notes: allocates a fixed query buffer for up to 64 runlists; callers depend on caching in `device->runlist`.
