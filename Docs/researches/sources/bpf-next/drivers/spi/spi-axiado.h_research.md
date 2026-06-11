# Research: sources/bpf-next/drivers/spi/spi-axiado.h

Source group: `group-003301-eca559b1f21e`
Grouped report: `Docs/researches/groups/group-003301-eca559b1f21e_research.md`

## `sources/bpf-next/drivers/spi/spi-axiado.h`
- Purpose: register map, bit definitions, constants, and the controller-private `struct ax_spi` for the Axiado driver.
- Important configuration: fixed `FIFO_DEPTH` of 256 bytes, default divider `AX_SPI_SCD_DEFAULT`, `AX_SPI_DEFAULT_NUM_CS = 4`, command buffer size `16`, RX drain limit `24`, transfer timeout `1000`, autosuspend `3000 ms`.
- Key fields in `struct ax_spi`: MMIO/clocks, cached clock rate and speed, TX/RX buffer pointers and counts, detected FIFO depth, two RX word-unpack buffers (`*_for_irq` and normal), plus `rx_discard`/`rx_copy_remaining`.
- Dependencies/integration: consumed entirely by `spi-axiado.c`; the register bits mirror the IP block interface and effectively define the ABI between driver logic and hardware.
- Risks: several comments and names suggest hand-maintained definitions with typos (`TRESHOLD`, `Enabel`) and the FIFO depth is hard-coded even though the `.c` code presents it as “detected”. Target-select encodings are compact and easy to misuse if CR2 layout changes.
- Study notes: this header makes clear the driver only targets 8-bit words and host mode, and that RX FIFO handling is central enough to deserve dedicated state in the private struct.
