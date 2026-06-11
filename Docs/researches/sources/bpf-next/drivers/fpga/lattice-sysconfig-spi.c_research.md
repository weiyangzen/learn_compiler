# Research: sources/bpf-next/drivers/fpga/lattice-sysconfig-spi.c

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/lattice-sysconfig-spi.c`
- Purpose: SPI transport binding for the generic Lattice sysCONFIG programming core.
- Important symbols: SPI callbacks `sysconfig_spi_cmd_transfer()`, `sysconfig_spi_bitstream_burst_init()`, `sysconfig_spi_bitstream_burst_write()`, `sysconfig_spi_bitstream_burst_complete()`, and `sysconfig_spi_probe()`.
- Dependencies: SPI core, OF/SPI ID matching, and the shared `sysconfig_probe()` entry from `lattice-sysconfig.c`.
- Integration role: Supplies transport-specific callbacks and speed validation, then delegates the FPGA-manager behavior to the generic sysCONFIG core.
- Risks: SPI bus is explicitly locked across the bitstream burst and only released in `_complete()`. Error handling must preserve that invariant; init path unlocks on immediate failure.
- Study notes: This is a thin adapter. Most real protocol logic is in `lattice-sysconfig.c`; this file mainly owns SPI bus lifetime and max-speed policy.
