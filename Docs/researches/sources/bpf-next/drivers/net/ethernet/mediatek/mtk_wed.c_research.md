# Research: sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed.c

Source group: `group-002547-a7ba5f5137ef`
Grouped report: `Docs/researches/groups/group-002547-a7ba5f5137ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_wed.c`
- Purpose: implements WED (Wireless Ethernet Dispatch) offload orchestration: hardware registration, attach/detach, DMA/ring/buffer provisioning, reset flows, IRQ setup, RRO/AMSDU support, and TC/WED/PPE coordination.
- Important symbols/config: global `hw_list[3]` and `hw_lock`; per-SoC descriptors `mt7622_data`, `mt7986_data`, `mt7988_data`; attach/start/reset entrypoints such as `mtk_wed_attach`, `mtk_wed_start`, `mtk_wed_reset_dma`, `mtk_wed_add_hw`; buffer/ring allocators for TX BM, RX BM, HWRRO, AMSDU, MIOD/FDBK; `mtk_wed_ppe_check` bridges WED-delivered packets back into PPE subflow logic.
- Dependencies: `linux/soc/mediatek/mtk_wed.h`, `mtk_eth_soc.h`, `mtk_ppe.h`, `mtk_wed.h`, `mtk_wed_wo.h`, platform/DT/syscon/DMA/debugfs, and wireless-driver callbacks embedded in `struct mtk_wed_device`.
- Integration role: shared offload backend between the Ethernet driver and MediaTek WLAN drivers, exporting ops through `mtk_soc_wed_ops`, managing shared hardware instances, and coordinating TC flower offload through the Ethernet PPE path.
- Risks/study notes: reset/start sequencing is highly stateful and version-dependent; correctness depends on many poll loops, barrier-sensitive descriptor formats, and side effects across WED/WDMA/WPDMA/WO blocks; global shared state means lifetime and cross-device ordering matter; fixed-address WO reset handling is very SoC-specific.
