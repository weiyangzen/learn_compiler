# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/fsp.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/fsp.h`
FSP subdevice definition for very new hardware. `struct nvkm_fsp` is a subdevice plus Falcon; exported helpers verify and boot GSP FMC images with hash/public-key/signature material, and constructors exist for GH100/GB100/GB202. Integration role is secure bootstrap support adjacent to GSP/Falcon firmware. Security sensitivity is the main risk.
