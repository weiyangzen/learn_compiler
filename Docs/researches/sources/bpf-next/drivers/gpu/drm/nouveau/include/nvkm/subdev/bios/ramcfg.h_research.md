# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/ramcfg.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/ramcfg.h`
Very dense RAM configuration/timing carrier. `struct nvbios_ramcfg` packs many version-specific bitfields for rammap/ramcfg/timing tables plus selected timing slots, and exposes count/index helpers. Integration role is normalization of several generations of memory-configuration BIOS tables into one struct. Risk is high because bitfield layout and version-specific reuse are fragile.
