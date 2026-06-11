# Research: sources/bpf-next/drivers/spi/spi-fsi.c

Source group: `group-003303-1a56dfe601f2`
Grouped report: `Docs/researches/groups/group-003303-1a56dfe601f2_research.md`

## `sources/bpf-next/drivers/spi/spi-fsi.c`
- Purpose: SPI controller driver layered over IBM FSI-attached SPI engines, programming an intermediate FSI2SPI bridge and a sequencer-based SPI engine.
- Important symbols: `fsi_spi_read_reg()` / `fsi_spi_write_reg()` serialize bridge access under `bridge->lock`; `fsi_spi_transfer_init()` ensures idle/clean state and programs clock config; `fsi_spi_transfer_one_message()` builds a compact sequencer program with `SPI_FSI_SEQUENCE_*` opcodes.
- Dependencies: FSI subsystem, OF child nodes, SPI controller APIs, jiffies-based polling.
- Integration role: a single FSI bridge device can expose multiple SPI controllers, one per available child node with its own `reg` base offset.
- Risks: hard transfer limits are enforced in software (`SPI_FSI_MAX_TX_SIZE = 40`, `SPI_FSI_MAX_RX_SIZE = 8`); transfer sequencing only supports TX-first, optional immediate RX or second TX. Status errors force a reset and return `-EREMOTEIO`/`-EIO`.
- Study notes: mux validation via `FSI_MBOX_ROOT_CTRL_8_SPI_MUX` is mandatory before using the bridge; the code is strongly sequencer-centric, not FIFO-centric.
