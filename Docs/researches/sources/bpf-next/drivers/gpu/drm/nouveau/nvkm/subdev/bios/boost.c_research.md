# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/boost.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/boost.c`
Purpose: parser for performance boost tables in BIT `'P'`. Important symbols: `nvbios_boostTe/Ee/Ep/Em/Se/Sp`; entries expose `pstate`, min/max frequencies, and subentries expose a `domain`, percentage, and min/max bounds. Dependencies/integration: BIT `'P'` and frequency scaling convention of multiplying stored units by 1000. Risks/study: version handling is minimal (`0x11` table layout only at top level); callers must carry returned `cnt/len` to parse subentries correctly.
