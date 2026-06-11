# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/priv.h

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/priv.h`
Purpose: private bus subsystem declarations. Important symbols/config: `struct nvkm_bus_func` defines backend hooks `init`, `intr`, optional `hwsq_exec`, and `hwsq_size`; declares `nvkm_bus_new_()` and shared NV50 helpers. Integration role: chip-specific bus backends plug into this interface.
