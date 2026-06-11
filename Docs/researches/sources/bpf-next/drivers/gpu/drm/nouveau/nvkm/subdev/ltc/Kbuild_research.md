# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/Kbuild

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/Kbuild`
Purpose/role: build manifest for LTC subdevice objects across GPU generations. Important configuration: always includes `base.o` plus per-chip implementations from `gf100` through `ga102`. Dependencies/integration: ties subdevice sources into `nvkm-y`. Risks/study notes: no conditional logic here; chipset selection happens in C constructors elsewhere.
