# Research: sources/bpf-next/drivers/spi/spi-xilinx.c

Source group: `group-003312-7ab29a46300f`
Grouped report: `Docs/researches/groups/group-003312-7ab29a46300f_research.md`

## `sources/bpf-next/drivers/spi/spi-xilinx.c`
- Purpose: host-mode Xilinx SPI controller driver built on `spi_bitbang`, supporting MMIO variants with little- or big-endian register access and optional IRQ acceleration.
- Important symbols/config: Xilinx SPI/IPIF register sets (`XSPI_*`, `XIPIF_*`), private `struct xilinx_spi`, runtime-detected `read_fn`/`write_fn` endianness helpers, `buffer_size` discovered by filling the TX FIFO at probe time.
- Transfer path: `spi_bitbang` callbacks implement chip select, per-transfer setup, and `xilinx_spi_txrx_bufs()`. Large transfers or forced mode use `TX_EMPTY` IRQ completion; small transfers poll status and drain RX FIFO directly.
- Dependencies/integration: platform driver, DT compatibles for AXI/XPS SPI IP, optional platform data for chipselect count/devices, `spi_new_device()` for pdata-described children, optional IRQ.
- Risks: TX/RX helpers cast byte pointers directly to `u16 *` / `u32 *`, so unaligned SPI buffers can be problematic; stall detection/recovery exists but only after polling suspicious status combinations; driver assumes fixed hardware clock because no software baud-rate control exists here.
- Study notes: endianness detection is done by writing `XSPI_CR_LOOP` before reset and rereading it; manual target selection uses the SSR register with inactive polarity tracked in `cs_inactive`.
