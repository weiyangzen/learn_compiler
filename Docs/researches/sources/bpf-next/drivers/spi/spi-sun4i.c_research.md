# Research: sources/bpf-next/drivers/spi/spi-sun4i.c

Source group: `group-003310-9cfcc752a6c0`
Grouped report: `Docs/researches/groups/group-003310-9cfcc752a6c0_research.md`

## `sources/bpf-next/drivers/spi/spi-sun4i.c`
- Purpose: Allwinner sun4i/A10 SPI host controller driver using FIFO interrupts and runtime PM.
- Important symbols: `struct sun4i_spi` stores transfer buffers, remaining length, clocks, and completion; `sun4i_spi_transfer_one()` programs mode bits, clock divider, burst/xmit counters, seeds the TX FIFO, enables FIFO/complete interrupts, and waits for completion; IRQ handler services transfer-complete, RX FIFO 3/4-full, and TX FIFO 3/4-empty events.
- Dependencies/config: relies on two clocks (`ahb`, `mod`), MMIO registers, runtime PM callbacks, GPIO descriptor CS, and OF compatible `allwinner,sun4i-a10-spi`.
- Integration role: standard SPI host with manual CS control, 8-bit words only, and max transfer size constrained by 24-bit hardware counters.
- Risks/study notes: comments note a hardware quirk where filling the FIFO completely causes timeout, so the driver seeds only `FIFO_DEPTH - 1`; timeout computation is heuristic; controller uses manual CS and explicitly fixes inactive-CS polarity to avoid unwanted low-idle behavior.
