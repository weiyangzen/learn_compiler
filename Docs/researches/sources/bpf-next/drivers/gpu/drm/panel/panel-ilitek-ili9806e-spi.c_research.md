# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9806e-spi.c

Source group: `group-001760-bef327741dfd`
Grouped report: `Docs/researches/groups/group-001760-bef327741dfd_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9806e-spi.c`
- Purpose: SPI/MIPI-DBI frontend for ILI9806E panels, again reusing the shared core.
- Important symbols: `struct ili9806e_spi_panel_desc` carries mode, bus format/flags, and SPI init callback; `struct ili9806e_spi_panel` stores SPI device, `mipi_dbi`, and descriptor; `rk050hr345_ct106a_init()` programs the panel over DBI commands.
- Configuration/data: one descriptor `rk050hr345_ct106a_desc` with 480x854 timing, RGB888 1x24 bus format, and DE/posedge bus flags. Probe initializes DBI transport with `mipi_dbi_spi_init()` and then delegates panel registration to `ili9806e_probe()`.
- Dependencies: SPI, MIPI DBI, DRM panel core, media bus format definitions, shared ILI9806E core.
- Integration role: exposes the panel as a DPI connector while using SPI only for command transport, mirroring the architectural split also seen in `ili9341`.
- Risks: `ili9806e_spi_prepare()` does not send generic sleep-out/display-on itself; it depends entirely on the descriptor init sequence to do whatever the panel needs. `unprepare()` always returns 0 unless power-off logging is needed, so panel-off command failures are swallowed.
- Study notes: compared with the DSI frontend, this file adds connector bus-format metadata in `get_modes()`, which is essential for downstream RGB interface wiring.
