# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/fuse.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/fuse.h`
Fuse subdevice wrapper. `struct nvkm_fuse` adds a spinlock over the generic subdev and exports `nvkm_fuse_read()` plus per-generation constructors. Integration role is reading hardware fuse/config bits used by many other subsystems.
