# Research: sources/bpf-next/drivers/staging/greybus/fw-core.c

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/fw-core.c`
- Purpose: Greybus firmware bundle driver that discovers management, download, SPI, and authentication CPorts inside one firmware-management bundle and initializes the corresponding protocol helpers.
- Important symbols: `struct gb_fw_core` stores up to four connections; `to_fw_mgmt_connection()` exposes the management connection to other code; `gb_fw_spi_connection_init()` bridges Greybus SPI into `spilib`.
- Configuration/integration role: probe parses all bundle CPorts, enforces uniqueness per protocol, requires management CPort, then initializes optional download/SPI/CAP pieces before mandatory management init; partial failures on optional connections disable only that feature.
- Dependencies: Greybus bundle/connection APIs, firmware/CAP helper entrypoints from `firmware.h`, and `gb_spilib_master_init()` from `spilib.h`.
- Risks: optional connection creation failures are logged but not fatal, so deployed capability may differ from hardware descriptor intent; management init failure tears everything down; runtime PM contains a quirk-based workaround for interfaces lacking S2 loader PM support.
- Study notes: good file to read first for firmware stack topology because it shows ownership boundaries and lifecycle ordering across subdrivers.
