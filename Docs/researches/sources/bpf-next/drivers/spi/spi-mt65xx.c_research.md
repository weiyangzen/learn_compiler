# Research: sources/bpf-next/drivers/spi/spi-mt65xx.c

Source group: `group-003306-d7e451aa03ed`
Grouped report: `Docs/researches/groups/group-003306-d7e451aa03ed_research.md`

## `sources/bpf-next/drivers/spi/spi-mt65xx.c`

- Purpose: MediaTek SPI master driver with two execution models: normal SPI transfers (FIFO or DMA) and SPI-MEM support for newer IPM-style controllers.
- Important symbols/configuration: `struct mtk_spi_compatible` gates per-SoC behavior (`need_pad_sel`, `must_tx`, `enhance_timing`, `dma_ext`, `no_need_unprepare`, `ipm_design`); `struct mtk_spi` stores live transfer/DMA/QoS state; `mtk_spi_of_match[]` binds DT compatibles to those capability sets; `mediatek,pad-select` is required on pad-select variants.
- Dependencies: Linux SPI core, SPI-MEM (`spi_controller_mem_ops`), runtime PM, PM QoS, clk framework, DMA mapping/scatterlists, GPIO CS descriptors, threaded IRQ handling.
- Integration role: `mtk_spi_probe()` allocates/registers a `spi_controller`, wires `transfer_one`, `set_cs`, `can_dma`, message prepare/unprepare, and optionally `mem_ops`; runtime suspend/resume mainly gates clocks, while `prepare_message()` reprograms timing/mode before each message.
- Risks: behavior is highly SoC-dependent and register layouts diverge under `enhance_timing`/`ipm_design`; DMA path assumes scatterlist-backed buffers and splits transfers on packet-size boundaries; SPI-MEM path allocates/maps temporary buffers and depends on completion IRQ timing; timeout math in `mtk_spi_transfer_wait()` is heuristic.
- Study notes: focus first on `mtk_spi_hw_init()`, `mtk_spi_prepare_transfer()`, `mtk_spi_setup_packet()`, DMA/FIFO split, then `mtk_spi_mem_exec_op()` for the IPM-only SPI-MEM flow.
