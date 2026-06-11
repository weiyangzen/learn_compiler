# Research: sources/bpf-next/drivers/spi/spi-rb4xx.c

Source group: `group-003308-f7b5f83a18d3`
Grouped report: `Docs/researches/groups/group-003308-f7b5f83a18d3_research.md`

## `sources/bpf-next/drivers/spi/spi-rb4xx.c`
- Purpose: bit-banged SPI master for MikroTik RB4xx boards using AR71xx GPIO-style SPI registers rather than a general FIFO engine.
- Important symbols/configuration: `struct rb4xx_spi` is just MMIO base plus clock. Register access uses raw reads/writes to `AR71XX_SPI_REG_IOC/RDS/FS`. `do_spi_clk()` and `do_spi_byte()` clock out single-bit transfers; `do_spi_clk_two()` / `do_spi_byte_two()` use CS2 as a second data line for a board-specific dual-bit mode.
- Transfer behavior: `rb4xx_transfer_one()` selects a CS pattern based on chip select number, then transmits each byte either single-bit or `SPI_NBITS_DUAL` depending on `t->tx_nbits`. Optional RX bytes are sampled from `AR71XX_SPI_REG_RDS` after each transmitted byte.
- Integration role: very small `spi_controller` with `SPI_CONTROLLER_MUST_TX`, 3 chip selects, only 8-bit words, and an explicit `set_cs` that mostly deselects both flash/CPLD lines after each command because real assertion is fused into data clocking.
- Hardware/board assumptions: comments note CS0 is shared by boot flash and CPLD, with protocol design avoiding clashes; CS2 doubles as a second data line for CPLD/MMC-related usage.
- Risks/study notes: this is highly board-specific and not a generic SPI engine. There is no IRQ or DMA path, no speed programming, and correctness depends on shared-register semantics between CS and data lines.
