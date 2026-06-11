# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/priv.h

Source group: `group-001738-06f4c6281c12`
Grouped report: `Docs/researches/groups/group-001738-06f4c6281c12_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/device/priv.h`
Purpose: private device-engine umbrella header exposing constructor/init/fini entry points and pulling in the full subdevice/engine surface needed by device backends. Important symbols: `nvkm_device_ctor()`, `nvkm_device_init()`, `nvkm_device_fini()`. Dependencies/integration: includes essentially every subdevice/engine interface, so it is the central compile-time dependency hub for `pci.c`, `tegra.c`, and `user.c`. Risks/study notes: high include fan-out increases rebuild coupling; good file to inspect first when following device composition.
