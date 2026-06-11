# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/volt.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/volt.c`
Purpose: parses voltage-control tables and per-VID entries. Important symbols: `nvbios_volt_table/parse/entry/entry_parse`; supports versions `0x12`, `0x20`, `0x30`, `0x40`, `0x50`, exposing GPIO/PWM control mode, VID mask, base/step ranges, and entry voltages. Dependencies/integration: BIT `'P'` and voltage regulator control code elsewhere. Risks/study: `0x50` mixes GPIO and PWM semantics behind flag bits; range calculations depend on signed/unsigned interpretation of `step`.
