# Research: sources/bpf-next/drivers/spi/spi-cavium-thunderx.c

Source group: `group-003302-7ec63dcc1048`
Grouped report: `Docs/researches/groups/group-003302-7ec63dcc1048_research.md`

## `sources/bpf-next/drivers/spi/spi-cavium-thunderx.c`
- Purpose: PCI wrapper for the same Cavium/Octeon-style SPI engine, adapted to ThunderX register offsets and PCI resource discovery.
- Important symbols/configuration: `thunderx_spi_probe()` uses managed PCI enable/region/iomap, gets a clock, programs different register offsets (`0x1000`-based), and reuses `octeon_spi_transfer_one_message`.
- Dependencies: PCI core, managed PCI helpers, optional clock, shared Cavium SPI structures/helpers from `spi-cavium.h`.
- Integration role: bridges the shared Cavium transfer implementation to ThunderX hardware packaging and address map; marks controller half-duplex.
- Risks: fallback to `SYS_FREQ_DEFAULT` if clock rate is zero may hide platform description issues; otherwise the file is mostly glue.
- Study notes: the meaningful behavioral differences from Octeon are PCI setup, offset values, and `SPI_CONTROLLER_HALF_DUPLEX`.
