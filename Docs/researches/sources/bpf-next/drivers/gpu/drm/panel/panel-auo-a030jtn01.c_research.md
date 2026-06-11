# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-auo-a030jtn01.c

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-auo-a030jtn01.c`
- Purpose: SPI 3-wire regmap DRM panel driver for the AUO A030JTN01 320x480 DPI LCD.
- Important symbols: register defines for standby and porch fields, `a030jtn01_prepare()` power/reset/readback/setup sequence, `a030jtn01_has_reg()` readable/writeable register mask, fixed 60/50 Hz modes.
- Dependencies: SPI with `SPI_MODE_3 | SPI_3WIRE`, regmap, regulator, reset GPIO, optional OF backlight, DRM panel core.
- Integration role: similar to the ABT panel but with a smaller register map and an explicit porch programming step after reset.
- Risks: driver relies on a seemingly mandatory dummy `regmap_read()` after reset to avoid bad colors; that hardware quirk is undocumented and fragile. `spi_get_device_match_data()` expects ID-table data rather than OF `.data`.
- Study notes: this file is useful for studying how a driver encodes non-obvious silicon quirks in comments close to the workaround.
