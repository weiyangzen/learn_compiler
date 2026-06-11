# Research: sources/bpf-next/drivers/spi/spi-ppc4xx.c

Source group: `group-003308-f7b5f83a18d3`
Grouped report: `Docs/researches/groups/group-003308-f7b5f83a18d3_research.md`

## `sources/bpf-next/drivers/spi/spi-ppc4xx.c`
- Purpose: OF/platform SPI driver for IBM PPC4xx hardware with no FIFO. Every byte completion interrupts, so the driver is intentionally simple and warns in the header about CPU cost.
- Important symbols/configuration: `struct spi_ppc4xx_regs` maps one-byte registers (`mode/rxd/txd/cr/sr/cdm`); `struct ppc4xx_spi` holds bitbang state, completion, buffers, and OPB clock; `struct spi_ppc4xx_cs` caches the programmed mode byte per slave.
- Transfer engine: `spi_ppc4xx_txrx()` primes the first byte and waits for `spi_ppc4xx_int()`. The IRQ handler reads one byte from `rxd`, optionally queues the next byte into `txd`, and completes when `count == len`. It busy-waits briefly if interrupt timing races with `BSY`.
- Setup/config: `spi_ppc4xx_setupxfer()` clamps transfer speed against `spi->max_speed_hz`, computes `cdm = (opb_freq/speed)-1` with `opb_freq` pre-divided by 4, writes mode/CDM, and toggles chipselect inactive if the bus is idle. `spi_ppc4xx_setup()` maps Linux SPI mode flags into controller mode bits including the CPHA inversion note (`SCP` semantics differ from standard CPHA naming).
- Integration role: uses `spi_bitbang` rather than implementing `transfer_one`. Probe reads `clock-frequency` from the OPB compatible node, maps MMIO, requests IRQ, enables the shared SPI/I2C pinmux through `dcri_clrset(SDR0_PFC1, ...)`, and starts the bitbang core.
- Risks/study notes: only 8-bit words are supported (`SPI_BPW_MASK(8)`), no DMA exists, and throughput scales poorly because each byte interrupts. Device-tree clock data is mandatory. The driver assumes shared hardware pinmux state is safe to force in `spi_ppc4xx_enable()`.
