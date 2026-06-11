# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/intr.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/intr.h`
Core interrupt routing model. `struct nvkm_intr` describes a logical interrupt source with backend ops (`pending/unarm/rearm/block/allow/reset`) and a mapping table from subdev/vector to leaf/mask; `nvkm_inth` is a handler registration with priority and allow state. Integration role is device-wide IRQ fanout behind `nvkm_device.intr`. Risk is correctness of leaf/mask mapping and synchronization across arm/block/reset paths.
