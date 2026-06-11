# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvif/device.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/device.c`
Purpose: wraps device object creation, mapping, destruction, and time reads. Important symbols: `nvif_device_ctor/dtor/map/time`. Dependencies/integration: device time can come either from a usermode object fast path or a method call fallback. Risks/study notes: `runlist` cache ownership is local to this struct and freed in dtor.
