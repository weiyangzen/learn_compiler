# Research: sources/bpf-next/drivers/spi/spi-xlp.c

Source group: `group-003312-7ab29a46300f`
Grouped report: `Docs/researches/groups/group-003312-7ab29a46300f_research.md`

## `sources/bpf-next/drivers/spi/spi-xlp.c`
- Purpose: Broadcom/Netlogic XLP platform SPI master with interrupt-driven FIFO transfers, per-CS register windows, and fixed 28-byte chunking to work around controller transfer limits.
- Important symbols/config: per-CS register layout via `SPI_CS_OFFSET`, command/status/interrupt/fifo registers, `struct xlp_spi_priv`, `XLP_SPI_XFER_SIZE` (`28` bytes), `XLP_SPI_FDIV_MIN/MAX`.
- Transfer path: `xlp_spi_transfer_one()` sets current CS and “continue CS” flag, then `xlp_spi_txrx_bufs()` splits large transfers into 28-byte blocks handled by `xlp_spi_xfer_block()`. Blocks prefill TX FIFO, start a command, wait for completion IRQ, and drain RX FIFO as interrupts arrive.
- Dependencies/integration: platform resources, IRQ, clock framework, SPI core `setup` + `transfer_one`, ACPI IDs `"BRCM900D"` / `"CAV900D"`.
- Risks: `struct xlp_spi_priv` stores `struct device dev` by value and later assigns `xspi->dev = spi->dev`, which copies a kernel device object instead of storing a pointer; `xlp_spi_xfer_block()` waits on `done` without a visible `reinit_completion()`, so repeated transfers depend on prior completion state; success/error contract is brittle because higher-level code treats any nonzero `xlp_spi_txrx_bufs()` return as failure.
- Study notes: mode programming is per-CS in `xlp_spi_setup()`, with CPOL/CPHA/CS polarity/LSB-first mapped into the controller config and an RX-capture quirk enabled at the fastest divider.
