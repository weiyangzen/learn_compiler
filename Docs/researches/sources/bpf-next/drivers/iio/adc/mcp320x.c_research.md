# Research: sources/bpf-next/drivers/iio/adc/mcp320x.c

Source group: `group-001932-b7232659a93f`
Grouped report: `Docs/researches/groups/group-001932-b7232659a93f_research.md`

## `sources/bpf-next/drivers/iio/adc/mcp320x.c`
- Purpose: shared SPI IIO driver for multiple Microchip ADC families from MCP300x/MCP320x/MCP3301 through MCP355x, covering different resolutions and wire formats under one implementation.
- Important symbols/config: `mcp320x_chip_infos[]` binds channels/resolution/conversion time by device; `mcp320x_channel_to_tx_data()` builds selection frames for multiplexed parts; `mcp320x_adc_conversion()` contains all per-family decode logic, including signed MCP3301 and special overrange handling for MCP355x 22-bit parts.
- Dependencies: SPI, `vref` regulator, direct-mode IIO only. MCP355x parts also use a dedicated CS-pulse conversion-start message and sleep for `conv_time`.
- Integration role: `probe()` selects chip info by SPI ID, prepares SPI messages/transfers, performs a special double-conversion wake/reset sequence for MCP355x devices, enables `vref`, and registers the IIO device.
- Risks: one driver spans many framing/bit-layout variants, so `device_index` drives a lot of implicit behavior; MCP355x handling depends on SPI mode (`SPI_CPOL`) for data-ready bit stripping; no buffered mode or per-device validation beyond ID tables.
- Study notes: `mcp320x_adc_conversion()` is the key function. Channel tables encode single-ended plus differential views; scale is always regulator voltage over `2^resolution`.
