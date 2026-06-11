# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/Kbuild

Source group: `group-001752-9f26a4227bd3`
Grouped report: `Docs/researches/groups/group-001752-9f26a4227bd3_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mc/Kbuild`
Purpose/role: build manifest for MC (master control) subdevice implementations from NV04 through GA100. Important configuration: includes common `base.o` and many chipset-specific files. Dependencies/integration: feeds `nvkm-y`. Risks/study notes: constructor selection is elsewhere; this file just guarantees all variants are linkable.
