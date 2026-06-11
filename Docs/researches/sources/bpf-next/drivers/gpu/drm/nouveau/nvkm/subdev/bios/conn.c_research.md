# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/conn.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/conn.c`
Purpose: parses connector metadata tables referenced from DCB. Important symbols: `nvbios_connTe/Tp/Ee/Ep`; versions `0x30` and `0x40` decode connector `type`, `location`, HPD, DP, DI, SR, and LCDID fields. Dependencies/integration: depends on `dcb_table()` and is later consumed by init scripts via `init_conn()`. Risks/study: short entry lengths are tolerated with partial decoding; bitfield packing across bytes is format-sensitive.
