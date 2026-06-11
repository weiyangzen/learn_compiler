# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/i2c.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/i2c.c`
Purpose: parses BIOS I2C bus descriptors from DCB or BMP fallbacks. Important symbols: `dcb_i2c_table/entry/parse`; normalizes several bus types (`NV04_BIT`, `NVIO_BIT`, `NVIO_AUX`, `PMGR`, etc.) into `drive/sense/share/auxch`. Dependencies/integration: foundational for scripts and display code selecting BIOS-described I2C/AUX buses. Risks/study: versions `>=0x42` are rejected; BMP fallback uses hardcoded offsets and defaults, so legacy cards behave differently from DCB-backed ones.
