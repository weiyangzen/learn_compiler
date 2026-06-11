# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/image.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/image.h`
Simple image enumeration API over BIOS ROM contents. `struct nvbios_image` reports base/size/type/last, and `nvbios_image()` iterates them. Integration role is multi-image VBIOS discovery for option ROM parsing.
