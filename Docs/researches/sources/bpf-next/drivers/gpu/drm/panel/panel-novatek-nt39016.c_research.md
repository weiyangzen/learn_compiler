# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt39016.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt39016.c`
- Purpose: SPI-controlled TFT panel driver for NT39016, driving a DPI output panel through register programming over 3-wire SPI.
- Important symbols/config: Register enum and `nt39016_panel_regs[]` define the entire power-on register image; `nt39016_regmap_config` uses 6-bit register addresses plus padding and denies writes to specific ranges via `wr_table`.
- Dependencies/integration: Uses SPI regmap, one `power` regulator, one reset GPIO, DT-supplied backlight, and advertises display bus format/flags to the DRM connector (`MEDIA_BUS_FMT_RGB888_1X24`, sampling edge from panel info).
- Risks: Panel init depends entirely on the correctness of the baked register table; removal path calls `disable` and `unprepare` unconditionally, which assumes the device tolerates redundant shutdown.
- Study notes: `prepare()` powers up, pulses reset, then bulk-writes the register image; `enable()` flips `NT39016_REG_SYSTEM` to release reset/standby and delays 150 ms if a backlight exists. This is a non-DSI panel despite living under `drm/panel`.
