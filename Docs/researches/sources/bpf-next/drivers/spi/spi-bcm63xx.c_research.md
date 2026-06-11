# Research: sources/bpf-next/drivers/spi/spi-bcm63xx.c

Source group: `group-003301-eca559b1f21e`
Grouped report: `Docs/researches/groups/group-003301-eca559b1f21e_research.md`

## `sources/bpf-next/drivers/spi/spi-bcm63xx.c`
- Purpose: legacy Broadcom BCM63xx SPI controller driver for older 6348/6358-style cores, using a small register-map abstraction to support two hardware layouts.
- Key symbols: `struct bcm63xx_spi` stores register offsets, FIFO size, MMIO pointers, IRQ/completion, and clock. `bcm63xx_spi_transfer_one()` merges transfers opportunistically because the hardware cannot keep CS asserted between independent transfers. `bcm63xx_txrx_bufs()` writes the staged FIFO, issues the command, waits for IRQ completion, and copies RX data back out.
- Configuration model: per-SoC `reg_offsets[]` tables define the hardware ABI. `bcm63xx_spi_setup_transfer()` maps requested `speed_hz` to a discrete clock table and updates `SPI_CLK_CFG`.
- Dependencies/integration: SPI core with `transfer_one_message`, platform or OF matching, shared reset controller, runtime PM, IRQ completion. Supports only `SPI_CPOL | SPI_CPHA` and 8-bit words.
- Risks: merged transfers must share speed and cannot include delays; FIFO size is a hard ceiling. Read-only transfers need dummy bytes written because of a visible hardware “hidden accumulator” behavior. Prepend optimization is narrow: only one small leading TX transfer can be prepended.
- Study notes: this is a simpler predecessor to the HSSPI driver. The key design pattern is “message-level software composition to fake missing hardware CS semantics.”
