# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-orisetech-ota5601a.c

Source group: `group-001763-ba4d109872d0`
Grouped report: `Docs/researches/groups/group-001763-ba4d109872d0_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-orisetech-ota5601a.c`
- Purpose: SPI/regmap-driven TFT LCD panel driver for the Orisetech OTA5601A, exporting fixed VGA-like modes over a DPI connector.
- Important symbols/config: `ota5601a_panel_regs[]` is a page-switched vendor init table; `OTA5601A_CTL` is the simple on/off control register; panel metadata lives in `ota5601a_panel_info`.
- Dependencies/integration: Uses 3-wire SPI regmap, a single `power` regulator, reset GPIO, external DT backlight, and publishes bus format/flags from static panel info.
- Risks: Probe takes `panel_info` from `spi_device_id->driver_data`, not OF match data, so DT-only instantiation still depends on a matching SPI modalias path. Init comments note undocumented registers, so portability is low.
- Study notes: `prepare()` powers on, toggles reset, bulk-writes the init table, and waits 120 ms; `enable()/disable()` only flip `OTA5601A_CTL`. Two modes are provided for a `gpt3` panel identifier.
