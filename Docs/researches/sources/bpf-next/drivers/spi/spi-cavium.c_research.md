# Research: sources/bpf-next/drivers/spi/spi-cavium.c

Source group: `group-003302-7ec63dcc1048`
Grouped report: `Docs/researches/groups/group-003302-7ec63dcc1048_research.md`

## `sources/bpf-next/drivers/spi/spi-cavium.c`
- Purpose: shared transfer engine for Cavium MPI-based SPI controllers used by both Octeon and ThunderX wrappers.
- Important symbols/configuration: `octeon_spi_do_transfer()` builds `cvmx_mpi_cfg` and `cvmx_mpi_tx` words from SPI mode/speed/CS, writes up to `OCTEON_SPI_MAX_BYTES` per burst, and keeps CS asserted across chunks using `leavecs`; `octeon_spi_wait_ready()` polls the busy bit.
- Dependencies: shared ABI/layout definitions in `spi-cavium.h`, 64-bit MMIO accessors (`readq/writeq`), SPI core message iteration.
- Integration role: this is the only place real transaction semantics live for Cavium drivers; wrapper drivers only supply base address, offsets, and clock frequency.
- Risks: purely polling-based with `__delay(500)` busy waits; max transfer chunk is 9 bytes, so large messages loop frequently; no interrupt/DMA path; CS handling depends on hardware `leavecs` behavior.
- Study notes: watch `p->last_cfg` caching and `p->cs_enax` accumulation; the code writes each byte to separate 64-bit data slots before arming a transaction.
