# Research: sources/bpf-next/drivers/spi/spi-fsl-lib.h

Source group: `group-003303-1a56dfe601f2`
Grouped report: `Docs/researches/groups/group-003303-1a56dfe601f2_research.md`

## `sources/bpf-next/drivers/spi/spi-fsl-lib.h`
- Purpose: shared data-structure and helper declarations for Freescale SPI/eSPI code.
- Important symbols: `struct mpc8xxx_spi` stores transport state, DMA addresses, function pointers for word marshaling, and CPM-specific fields; `struct spi_mpc8xxx_cs` stores per-device mode/shift/accessor state.
- Dependencies: low-level I/O helpers and optional CPM/QE fields under config guards.
- Integration role: common private ABI across `spi-fsl-spi.c`, `spi-fsl-cpm.c`, and the library implementation.
- Risks: many behavior switches are encoded in `flags`; consumers must keep `get_rx`/`get_tx` and `rx_shift`/`tx_shift` coherent when changing word size or transport mode.
- Study notes: the inline register helpers are always big-endian, matching the Freescale register blocks in this subset.
