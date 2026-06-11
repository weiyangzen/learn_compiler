# Research: sources/bpf-next/drivers/dma/mediatek/mtk-uart-apdma.c

Source group: `group-001266-17fc89ac2f25`
Grouped report: `Docs/researches/groups/group-001266-17fc89ac2f25_research.md`

## `sources/bpf-next/drivers/dma/mediatek/mtk-uart-apdma.c`
- Purpose: MediaTek UART APDMA slave-DMA driver, exposing per-UART VFF rings as dmaengine slave channels for RX/TX.
- Important symbols: per-channel `struct mtk_chan` stores `dma_slave_config`, active descriptor, direction, IRQ, and RX residue state; `mtk_uart_apdma_start_tx()` and `_start_rx()` program VFF registers, thresholds, and optional high-address register `VFF_ADDR2`; `mtk_uart_apdma_prep_slave_sg()` only accepts `sglen == 1`.
- Dependencies/integration: depends on MediaTek 8250 UART binding, OF DMA xlate by channel ID, runtime PM, one MMIO resource and IRQ per channel, and `virt-dma`; supports `DMA_DEV_TO_MEM` and `DMA_MEM_TO_DEV` with 1-byte bus widths only.
- Risks/study notes: `tx_status()` always reports `c->rx_status`, so TX residue is not meaningful; alloc/free PM accounting looks suspicious because `alloc_chan_resources()` does `pm_runtime_resume_and_get()` then unconditional `pm_runtime_put_noidle()`, while free path does `pm_runtime_put_sync()`; pause/terminate manipulate registers directly and rely on `synchronize_irq()` for quiescence.
