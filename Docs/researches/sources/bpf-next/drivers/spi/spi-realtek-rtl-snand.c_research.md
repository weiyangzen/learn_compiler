# Research: sources/bpf-next/drivers/spi/spi-realtek-rtl-snand.c

Source group: `group-003308-f7b5f83a18d3`
Grouped report: `Docs/researches/groups/group-003308-f7b5f83a18d3_research.md`

## `sources/bpf-next/drivers/spi/spi-realtek-rtl-snand.c`
- Purpose: Realtek SPI-NAND flash controller driver implemented as a `spi-mem` controller with small-transfer programmed I/O and larger-transfer DMA.
- Important symbols/configuration: `struct rtl_snand` stores `regmap`, device pointer, and a completion. Register set includes command/address staging (`SNAFWCMR/SNAFRCMR/SNAFWDR/SNAFRDR`), DMA trigger/status registers (`SNAFDTR/SNAFDIR/SNAFDLR/SNAFDRSAR`), and status bits (`SNAFSR_*`). `CMR_LEN()` and `CMR_WID()` encode transfer length and bus width.
- Transfer engine: `rtl_snand_xfer_head()` asserts CS, sends opcode, optionally address on single-width then multi-width phases, and issues dummy cycles. `rtl_snand_xfer()` loops over data in up to 4-byte chunks using programmed reads/writes. `rtl_snand_dma_xfer()` maps the data buffer, configures DMA IRQ enable, slices large transfers into controller-specific maximum lengths, triggers DMA, and waits on `rtl_snand_irq()`.
- Integration role: exposed solely through `spi_controller_mem_ops` (`supports_op`, `exec_op`). `rtl_snand_dma_op()` selects DMA for data payloads larger than 32 bytes. Probe builds a 32-bit MMIO regmap, requests IRQ, sets a 32-bit DMA mask, and registers a 2-CS controller with dual/quad support bits.
- Risks/study notes: DMA code uses `op->data.buf.in` in `dma_map_single()` even for output transfers, which is unusual and worth reviewing carefully in context of the `spi_mem_op` union. IRQ logic considers certain status bits as “not ours” and otherwise clears `SNAFDIR_DMA_IP` to acknowledge DMA completion.
- Study note: command/address/dummy/data phases are handled very explicitly, making this a good file to read for a simple `spi-mem` controller implementation with mixed PIO/DMA.
