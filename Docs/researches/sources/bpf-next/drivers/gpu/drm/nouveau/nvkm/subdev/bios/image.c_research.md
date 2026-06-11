# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/image.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/image.c`
Purpose: enumerates ROM images and reads PCIR/NPDE metadata. Important symbols: `nvbios_imagen()` validates ROM signatures and reads `pcir` plus optional `npde`; `nvbios_image()` iterates images while temporarily disabling `imaged_addr` rebasing. Dependencies/integration: used by `nvkm_bios_new()` and `shadow.c` to size/follow multi-image ROMs. Risks/study: image type `0x70` is treated specially as always-last; rebasing suppression is easy to miss when debugging image walking.
