# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9341.c

Source group: `group-001760-bef327741dfd`
Grouped report: `Docs/researches/groups/group-001760-bef327741dfd_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9341.c`
- Purpose: SPI + MIPI-DBI based driver for ILI9341 panels used in DPI/RGB mode, with one concrete board configuration (`st,sf-tc240t-9370-t`).
- Important symbols: `struct ili9341_config` is a large register image for board-specific initialization; `ili9341_dpi_init()` emits the whole setup over MIPI DBI; `ili9341_dpi_*` panel ops handle regulator/reset power sequencing and mode reporting.
- Configuration/data: `ili9341_stm32f429_disco_data` defines timings, power/VCOM/gamma/interface bytes, RGB polarity, address windows, and pixel format. Probe requires optional `reset` and `dc` GPIOs and uses `mipi_dbi_spi_init()`.
- Dependencies: backlight header is included but not used in visible code; actual dependencies are SPI, MIPI DBI, regulator bulk API, DRM panel core, DT/spi match tables.
- Integration role: board-specific panel driver exposing a DPI connector while using SPI only for panel control/command transport.
- Risks: configuration is highly static and cast away from `const` in `ili9341_dpi_init()` for no visible reason. No external/backlight hookup. The file header mentions “dbi+dpi part”, but only the DPI/panel half is visible here.
- Study notes: this file is essentially “register-script-as-struct” rather than “register-script-as-callback”. Bus polarity bits are translated into DRM bus flags and sync flags in `get_modes()`.
