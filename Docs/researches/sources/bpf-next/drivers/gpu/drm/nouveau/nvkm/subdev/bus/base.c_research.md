# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/base.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/base.c`
Purpose: generic bus subdevice wrapper. Important symbols: `nvkm_bus_intr()`, `nvkm_bus_init()`, `nvkm_bus_new_()`, and the local `nvkm_subdev_func` vtable. Dependencies/integration: delegates all real behavior to `struct nvkm_bus_func` supplied by chip-specific backends. Risks/study: very small but central; missing backend hooks would fail at runtime, not here.
