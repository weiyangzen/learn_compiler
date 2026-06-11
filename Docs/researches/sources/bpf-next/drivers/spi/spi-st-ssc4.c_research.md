# Research: sources/bpf-next/drivers/spi/spi-st-ssc4.c

Source group: `group-003310-9cfcc752a6c0`
Grouped report: `Docs/researches/groups/group-003310-9cfcc752a6c0_research.md`

## `sources/bpf-next/drivers/spi/spi-st-ssc4.c`
- Purpose: ST SSC4 SPI host driver using interrupt-driven FIFO servicing on older STMicroelectronics SSC blocks.
- Important symbols: `struct spi_st` tracks transfer pointers, `bytes_per_word`, remaining words, and a completion; `spi_st_setup()` programs baud, CPOL/CPHA, bit order, loopback, data width, and enables FIFOs; `spi_st_transfer_one()` optionally converts even-length 8-bit transfers into 16-bit transfers for efficiency; IRQ drains RX FIFO and refills TX FIFO.
- Dependencies/config: uses platform MMIO, `irq_of_parse_and_map`, runtime PM, GPIO descriptor chip select requirement, SSC clock `"ssc"`, and OF compatible `st,comms-ssc4-spi`.
- Integration role: plain SPI host with `setup` and `transfer_one`; runtime suspend disables clock and selects sleep pinctrl state.
- Risks/study notes: completion wait is unbounded; the 8-bit-even-length optimization mutates `SSC_CTL` temporarily and assumes byte pairing is safe for all devices; setup rejects devices without GPIO CS, so native CS is not used.
