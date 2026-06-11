# Research: sources/bpf-next/drivers/dma/mediatek/Kconfig

Source group: `group-001266-17fc89ac2f25`
Grouped report: `Docs/researches/groups/group-001266-17fc89ac2f25_research.md`

## `sources/bpf-next/drivers/dma/mediatek/Kconfig`
- Purpose: Kconfig entries for three MediaTek DMA drivers: `MTK_HSDMA`, `MTK_CQDMA`, and `MTK_UART_APDMA`.
- Important configuration: all select `DMA_ENGINE` and `DMA_VIRTUAL_CHANNELS`; `MTK_CQDMA` additionally selects `ASYNC_TX_ENABLE_CHANNEL_SWITCH`; UART APDMA depends on `OF && SERIAL_8250_MT6577`, binding it tightly to the MediaTek 8250 UART stack.
- Integration/study notes: this file defines feature gating only; runtime channel counts and capabilities are delegated to device tree and the individual drivers.
