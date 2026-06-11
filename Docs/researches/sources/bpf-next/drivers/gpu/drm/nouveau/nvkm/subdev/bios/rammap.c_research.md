# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/rammap.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/rammap.c`
Purpose: parses RAM map entries and RAM config subentries, including synthetic conversion from perf entries. Important symbols: `nvbios_rammapTe/Ee/Ep/Em/Se/Sp`, plus `*_from_perf` helpers; versions `0x10` and `0x11` decode many bitfields into `struct nvbios_ramcfg`. Dependencies/integration: BIT `'P'`, timing/ramcfg logic, and code that coalesces memory straps with performance states. Risks/study: many fields are only partially understood and named by offsets/masks, so this is format-recovery code more than polished API.
