# Research: sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_wo.c

Source group: `group-002548-3cf0ec5924ab`
Grouped report: `Docs/researches/groups/group-002548-3cf0ec5924ab_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed_wo.c`
- Purpose: implements the WO side transport over CCIF: MMIO/regmap accessors, IRQ/tasklet handling, TX/RX descriptor rings, DMA buffer lifecycle, and top-level WO hardware init/deinit.
- Important symbols/configuration: `mtk_wed_wo_queue_alloc/refill/reset/free`, `mtk_wed_wo_queue_tx_skb()`, `mtk_wed_wo_rx_run_queue()`, `mtk_wed_wo_irq_tasklet()`, `mtk_wed_wo_hardware_init()`, and `mtk_wed_wo_init()`.
- Dependencies/integration: uses protocol validation and MCU event handlers from `mtk_wed_wo.h`/`mtk_wed_mcu.c`; consumes CCIF register definitions from `mtk_wed_wo.h`; allocates coherent descriptors and page-frag payload buffers for firmware messaging.
- Risks/study notes: exception handling is stubbed (`mtk_wed_wo_exception_init()` returns 0, no visible exception-IRQ processing beyond masking); correctness depends on DMA_DONE ownership bits and ring index discipline; the parsed DT node from `of_parse_phandle()` is only put on error paths in visible code, which is worth verifying.
