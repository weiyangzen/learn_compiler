# Research: sources/bpf-next/drivers/dma/mediatek/mtk-hsdma.c

Source group: `group-001266-17fc89ac2f25`
Grouped report: `Docs/researches/groups/group-001266-17fc89ac2f25_research.md`

## `sources/bpf-next/drivers/dma/mediatek/mtk-hsdma.c`
- Purpose: ring-based memcpy driver for MediaTek High-Speed DMA using one physical engine and multiple virtual channels.
- Important symbols: `struct mtk_hsdma_ring` holds coherent TX/RX descriptor rings plus `cb[]` metadata that maps RX completions back to `virt_dma_desc`s; `mtk_hsdma_issue_pending_vdesc()` slices a virtual transfer into PD-sized chunks (`MTK_HSDMA_MAX_LEN`) and pushes them into the hardware ring; `mtk_hsdma_free_rooms_in_ring()` is the core completion/reclaim path.
- Dependencies/integration: uses `virt-dma`, runtime PM, a SoC match table carrying `ddone/ls0` bit definitions, DT `dma-requests`, a single IRQ, and OF DMA xlate by channel ID; capability is `DMA_MEMCPY` only.
- Risks/study notes: one PC is shared across all VCs, so `hsdma->lock`, `vc.lock`, and `atomic_t nr_free` are key to reasoning; the driver cannot abort in-flight hardware descriptors and waits for them during `terminate_all`; `mtk_hsdma_probe()` calls `mtk_hsdma_hw_init()` without checking its return value, which is an obvious error-handling gap.
