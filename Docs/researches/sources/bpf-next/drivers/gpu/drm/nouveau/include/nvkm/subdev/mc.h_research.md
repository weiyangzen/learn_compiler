# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/mc.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/mc.h`
Master-control subdevice wrapper. `struct nvkm_mc` embeds `nvkm_intr`; exported helpers enable/disable/reset subdevices and manage interrupt masks. Integration role is power/reset/interrupt gating for device blocks. This is a central control surface, so wrong type/instance mapping is dangerous.
