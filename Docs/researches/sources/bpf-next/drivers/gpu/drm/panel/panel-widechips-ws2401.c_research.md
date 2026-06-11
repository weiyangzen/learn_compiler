# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-widechips-ws2401.c

Source group: `group-001767-5e8bc015f06c`
Grouped report: `Docs/researches/groups/group-001767-5e8bc015f06c_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-widechips-ws2401.c`
- Purpose: SPI/MIPI-DBI DPI panel driver for WideChips WS2401 as used by Samsung LMS380KF01; unusual versus the DSI drivers because it bridges SPI control with DPI pixel transport.
- Important symbols/config: `struct ws2401` owns `mipi_dbi`, regulators, reset, and optional internal backlight; `ws2401_power_on()` unlocks “level 2” commands and programs power/gamma/panel registers; `get_modes()` sets bus format `MEDIA_BUS_FMT_RGB888_1X24` and negative-edge pixel drive.
- Dependencies/integration/risks/study: depends on SPI, MIPI DBI helpers, external or internal backlight, and DRM DPI connector type; probe briefly powers panel to read MTP IDs; risks are vendor “magic” command ordering, internal/external backlight branch changing password lock state, and support being explicitly hard-coded to one known panel.
