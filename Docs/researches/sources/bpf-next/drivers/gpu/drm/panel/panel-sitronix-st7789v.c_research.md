# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-sitronix-st7789v.c

Source group: `group-001766-ee554137a3d6`
Grouped report: `Docs/researches/groups/group-001766-ee554137a3d6_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-sitronix-st7789v.c`
- Purpose: SPI DRM panel driver for ST7789V panels using 9-bit SPI framing and RGB interface timing setup.
- Important symbols/configuration: `struct st7789_panel_info` parameterizes mode, bus format/flags, inversion mode, and optional partial-mode windowing. `struct st7789v` holds SPI, power regulator, reset GPIO, and orientation.
- Core behavior: `st7789v_prepare()` derives pixel format and signal polarity from DRM mode and bus flags, powers/resets the panel, optionally checks controller ID, then programs porch, power, VCOM, gamma, RAM/RGB control, inversion, and optional partial-row addressing.
- Dependencies/integration: SPI transport with 9-bit words (`spi->bits_per_word = 9`), MIPI DCS command set, backlight via `drm_panel_of_backlight()`, panel orientation, and bus-format advertisement to the connector.
- Notable implementation detail: `st7789v_read_data()` reconstructs controller readback from packed 9-bit SPI responses; `st7789v_check_id()` is skipped if `SPI_NO_RX` is set.
- Risks/study notes: init values are largely hard-coded and shared across variants; partial mode assumes userspace uses the advertised native mode; ID mismatch only warns, so mis-described boards may still initialize; SPI readback bit unpacking is nontrivial and worth reviewing if IDs fail.
