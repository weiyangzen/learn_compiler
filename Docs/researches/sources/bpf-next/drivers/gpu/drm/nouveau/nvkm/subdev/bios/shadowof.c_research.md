# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadowof.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadowof.c`
Purpose: OpenFirmware BIOS shadow backend for PowerPC. Important symbols: `of_init/read/size/fini` and exported `nvbios_of`; reads `NVDA,BMP` from device tree and marks source as `ignore_checksum` and `no_pcir`. Dependencies/integration: only active under `__powerpc__`, otherwise exports an empty source struct. Risks/study: because `no_pcir` is set, `shadow.c` treats the whole blob as a single image.
