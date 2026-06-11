# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/cstep.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/cstep.c`
Purpose: parser for `cstep` clock/voltage stepping tables from BIT `'P'`. Important symbols: `nvbios_cstepTe/Ee/Ep/Em/Xe/Xp`; base entries map `pstate -> index`, extra entries provide `freq`, `voltage`, and two unknown bytes. Dependencies/integration: BIT `'P'`, raw BIOS reads, likely used by clock/power code outside this slice. Risks/study: some fields remain named `unkn[]`, so the format is only partly understood.
