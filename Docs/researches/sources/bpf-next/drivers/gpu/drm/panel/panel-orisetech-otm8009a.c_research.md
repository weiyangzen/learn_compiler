# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-orisetech-otm8009a.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-orisetech-otm8009a.c`
- Purpose: MIPI-DSI driver for the OTM8009A 480x800 panel, including a DSI-controlled 8-bit backlight path and a long vendor CMD2 init sequence.
- Important symbols/config: Extensive `MCS_*` constants encode address-shifted manufacturer commands; `dcs_write_cmd_at()` writes a low-byte address selector then the high-byte command; `prepared` gates backlight traffic.
- Dependencies/integration: Uses a single `power` regulator, optional reset GPIO, devm backlight registration, DSI video burst/LPM mode, and direct DCS writes for both panel init and brightness updates.
- Risks: Backlight update returns `-ENXIO` before prepare, so callers must tolerate deferred brightness programming. The init sequence mixes documented and explicitly undocumented commands.
- Study notes: `prepare()` powers up, performs reset toggling, then runs `otm8009a_init_sequence()`. `enable()` only enables the backlight; panel-on occurs during prepare, so DRM sequencing matters.
