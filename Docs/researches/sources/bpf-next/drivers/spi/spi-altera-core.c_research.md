# Research: sources/bpf-next/drivers/spi/spi-altera-core.c

Source group: `group-003299-09f5f6559989`
Grouped report: `Docs/researches/groups/group-003299-09f5f6559989_research.md`

## `sources/bpf-next/drivers/spi/spi-altera-core.c`
- Purpose: reusable core implementation for Altera SPI controllers, covering register access, chip select handling, and transfer logic.
- Important symbols: register offsets and status/control masks; `struct altera_spi` is expected from `<linux/spi/altera.h>`; exported functions are `altera_spi_irq()` and `altera_spi_init_host()`.
- Core logic: `altera_spi_txrx()` either runs a polling loop or enables RX-ready interrupts and starts the first word; `altera_spi_tx_word()` / `rx_word()` pack and unpack 1/2/4-byte words.
- Dependencies: regmap-backed register access supplied by bus-specific wrappers, SPI core host APIs, optional IRQ.
- Integration role: common engine used by both platform and DFL bus drivers to avoid duplicating transfer semantics.
- Risks: word packing is manual and endian-sensitive; transfer length is derived from `t->len / bytes_per_word`, so malformed transfer sizes would truncate logically. Errors from `altr_spi_readl/writel()` are mostly logged but not propagated through transfer hot paths.
- Study notes: CS handling uses the controller `SSO` bit plus `TARGET_SEL`, so board/bus wrappers only need to provide resource mapping and controller metadata.
