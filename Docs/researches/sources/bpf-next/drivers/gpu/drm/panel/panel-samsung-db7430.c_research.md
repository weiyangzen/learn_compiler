# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-db7430.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-db7430.c`
- Purpose: SPI/MIPI-DBI-driven Samsung DB7430 DPI panel driver for a 480x800 RGB display. It powers regulators, resets the controller, sends a large fixed register script, then uses DPI timings for video output while SPI only handles control.
- Important symbols/config: `struct db7430` contains `mipi_dbi`, `drm_panel`, reset GPIO, and two regulators; `db7430_power_on()` writes address mode twice, then a long init covering panel driving, source/gate control, timing, gamma, bias, DCDC, and VCL; `enable()` performs sleep exit, NVM load, CABC-related setup, then display on.
- Dependencies/integration/risks: depends on SPI transport via `mipi_dbi_spi_init()`, DT backlight via `drm_panel_of_backlight()`, and fixed media bus format `RGB888_1X24` with negative-edge pixel sampling. Many registers are labeled unknown, so maintainability depends on reverse-engineered behavior. There is no readback/ID validation, and backlight fallback is still a FIXME.
