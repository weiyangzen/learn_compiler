# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e63m0-spi.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e63m0-spi.c`
- Purpose: SPI/MIPI-DBI transport adapter for the shared `s6e63m0` core. It allocates a `mipi_dbi`, registers custom read commands, and passes SPI-specific read/write callbacks into the common probe path.
- Important symbols/config: `s6e63m0_dbi_read_commands` lists readable MCS IDs; `s6e63m0_spi_dcs_write()` uses `mipi_dbi_command_stackbuf()` then delays ~300us; probe calls `mipi_dbi_spi_init()` before the shared `s6e63m0_probe()`.
- Dependencies/integration/risks: the split cleanly isolates transport from panel policy. Since the common core owns panel state and backlight, this file is only transport glue. Study note: compare this with the DSI adapter to understand which constraints are in the panel logic versus the bus layer.
