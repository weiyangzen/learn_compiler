# Research: sources/bpf-next/drivers/spi/spi-cavium.h

Source group: `group-003302-7ec63dcc1048`
Grouped report: `Docs/researches/groups/group-003302-7ec63dcc1048_research.md`

## `sources/bpf-next/drivers/spi/spi-cavium.h`
- Purpose: shared Cavium SPI ABI/header defining controller state, register-offset helpers, hardware limits, and MPI register union layouts.
- Important symbols/configuration: `struct octeon_spi`, `struct octeon_spi_regs`, constants `OCTEON_SPI_MAX_BYTES`/`OCTEON_SPI_MAX_CLOCK_HZ`, offset macros `OCTEON_SPI_CFG/STS/TX/DAT0`, and large `union cvmx_mpi_*` bitfield descriptions for multiple Octeon generations.
- Dependencies: Linux clock/SPI types and architecture-specific endian bitfield layout assumptions.
- Integration role: provides the binary register contract used directly by `spi-cavium.c` and the two frontend drivers.
- Risks: bitfield unions are architecture/compiler-layout sensitive by nature; many SoC variant structs share names/fields but differ subtly.
- Study notes: this file is effectively the hardware programming manual encoded in C. Understanding `cvmx_mpi_cfg` and `cvmx_mpi_tx` explains nearly all of `spi-cavium.c`.
