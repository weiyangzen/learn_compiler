# Research: sources/bpf-next/drivers/i2c/busses/i2c-imx-lpi2c.c

Source group: `group-001909-fc7cf3d159e6`
Grouped report: `Docs/researches/groups/group-001909-fc7cf3d159e6_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-imx-lpi2c.c`
- Purpose: NXP i.MX low-power I2C driver supporting master transfers, atomic transfers, optional DMA, runtime PM, bus recovery, and target mode.
- Key symbols: `struct lpi2c_imx_struct` tracks clocks/MMIO/FIFO sizes, current buffers and counters, bitrate/mode, IRQ, bus recovery info, DMA state, and optional registered target; `struct lpi2c_imx_dma` encapsulates DMA channels, mapped buffers, RX command words, burst sizing, and fallback state; SoC-specific `imx_lpi2c_hwdata` toggles IRQ/clock runtime behavior.
- Flow/dependencies: `lpi2c_imx_xfer_common()` enables the master, emits START/STOP via `MTDR`, then selects atomic PIO, IRQ-driven PIO, or DMA; SMBus block reads use a special two-stage receive-command scheme in `lpi2c_imx_read_init()` to keep ACKs continuous; target mode is wired through `i2c_slave_event()` and shares the IRQ with master mode.
- Risks/study notes: DMA path is sophisticated and includes a second TX DMA stream to feed receive commands for long reads; fallback to PIO is allowed only before DMA actually starts (`using_pio_mode`); target reinitialization on system resume is explicit because register context is lost across power-down.
