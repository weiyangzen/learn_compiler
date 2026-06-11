# Research: sources/bpf-next/drivers/dma/mediatek/Makefile

Source group: `group-001266-17fc89ac2f25`
Grouped report: `Docs/researches/groups/group-001266-17fc89ac2f25_research.md`

## `sources/bpf-next/drivers/dma/mediatek/Makefile`
- Purpose: build wiring for the MediaTek DMA subtree.
- Important configuration: `CONFIG_MTK_UART_APDMA`, `CONFIG_MTK_HSDMA`, and `CONFIG_MTK_CQDMA` map directly to `mtk-uart-apdma.o`, `mtk-hsdma.o`, and `mtk-cqdma.o`.
- Integration/study notes: no shared object is built here; common behavior is reused through `../virt-dma.h` inside each driver.
