# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-lg-lg4573.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-lg-lg4573.c`
- Purpose: SPI-based DRM panel driver for an LG4573-controlled LCD.
- Important symbols: `lg4573_spi_write_u16()` serializes 16-bit command/data words; display setup is split into `lg4573_display_mode_settings()`, `lg4573_power_settings()`, and `lg4573_gamma_settings()` with hard-coded 16-bit arrays.
- Configuration/integration: this is a `spi_driver` exposing a DPI connector mode of 480x800; there are no regulators, GPIOs, or DT-controlled backlight resources in the visible code.
- Runtime flow: `enable()` calls `lg4573_init()` then `lg4573_power_on()` (`EXIT_SLEEP_MODE` then `SET_DISPLAY_ON`); `disable()` sends display-off then sleep-in; probe only sets up SPI and adds the panel.
- Risks: `lg4573_enable()` ignores the return value from `lg4573_init()`, so initialization failures can be masked by a later successful `display_on`; `struct lg4573` also contains an unused `videomode vm`, suggesting leftover or incomplete refactoring.
- Study notes: unlike the DSI drivers here, this one shows pure SPI transport for what are effectively MIPI DCS-style commands encoded into 16-bit words.
