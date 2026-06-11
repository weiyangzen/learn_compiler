# Research: sources/bpf-next/drivers/gpu/drm/tiny/panel-mipi-dbi.c

Source group: `group-001815-67cc0dbd726a`
Grouped report: `Docs/researches/groups/group-001815-67cc0dbd726a_research.md`

## `sources/bpf-next/drivers/gpu/drm/tiny/panel-mipi-dbi.c`
- Purpose: Generic DRM driver for MIPI DBI-compatible SPI panels whose controller init sequence is supplied via firmware rather than hard-coded C tables.
- Important symbols/config: `panel_mipi_dbi_check_commands()` validates a custom binary format (`panel_mipi_dbi_magic`, version 1) containing command/parameter records and NOP-based sleep directives. `panel_mipi_dbi_get_mode()` derives fixed mode geometry from DT `panel-timing`, recording porch offsets into `dbidev->top_offset/left_offset`. `panel_mipi_dbi_get_format()` maps DT `"format"` strings to primary fourcc/bpp and always includes `XRGB8888` fallback support.
- Dependencies: firmware loading, DT `compatible`/`panel-timing`, power and IO regulators, optional reset and shared `dc` GPIO, mipi-dbi transport/helpers, and fbdev DMA helpers.
- Integration role: This is the reusable “configurable panel” counterpart to the hard-coded panel drivers. Probe loads firmware named after the first DT compatible plus `.bin`, initializes mipi-dbi, builds a fixed-mode pipeline, and selects the fbdev fourcc based on bpp.
- Risks/study notes: The firmware command format is part of the effective ABI; malformed arrays are rejected with bounds checks. `write-only` DT disables DBI reads. Mode validation is strict: only back porch and pixel clock may vary beyond width/height, and dimensions must fit 16-bit MIPI DCS coordinates.
