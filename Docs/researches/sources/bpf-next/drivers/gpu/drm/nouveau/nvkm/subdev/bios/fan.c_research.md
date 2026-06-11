# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/fan.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/fan.c`
Purpose: parses the dedicated fan table in BIT `'P'`. Important symbols: `nvbios_fan_table`, `nvbios_fan_entry`, `nvbios_fan_parse`; entry 0 yields control type, duty bounds, and PWM frequency. Dependencies/integration: fills `struct nvbios_therm_fan` for thermal/fan control code. Risks/study: only table version `0x10` is handled and type `1` vs `2` is explicitly not understood.
