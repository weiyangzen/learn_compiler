# Research: sources/bpf-next/drivers/dma/mediatek/mtk-cqdma.c

Source group: `group-001266-17fc89ac2f25`
Grouped report: `Docs/researches/groups/group-001266-17fc89ac2f25_research.md`

## `sources/bpf-next/drivers/dma/mediatek/mtk-cqdma.c`
- Purpose: dmaengine memcpy driver for MediaTek Command-Queue DMA, modeling many virtual channels (`vc`) over a small pool of physical channels (`pc`) with per-PC FIFO queues.
- Important symbols: `struct mtk_cqdma_vdesc` supports parent/child descriptor splitting for transfers larger than `MTK_CQDMA_MAX_LEN`; `mtk_cqdma_start()` programs split 32/64-bit addresses; `mtk_cqdma_issue_vchan_pending()` feeds VC-issued work into the PC queue; IRQ top half clears `INT_FLAG` and defers completion/next-start work to per-PC tasklets.
- Dependencies/integration: uses `virt-dma`, runtime PM, clocks, DT properties `dma-requests` and `dma-channels`, and OF DMA registration via `of_dma_xlate_by_chan_id`; exposes only `DMA_MEMCPY`.
- Risks/study notes: shared queue ordering and locking are central; `mtk_cqdma_probe()` defaults missing DT properties to 32 VCs / 3 PCs; removal tears down tasklets and IRQs explicitly; visible timeout/error paths mostly log and continue, so study how callers react to `DMA_ERROR` and partial queue progress.
