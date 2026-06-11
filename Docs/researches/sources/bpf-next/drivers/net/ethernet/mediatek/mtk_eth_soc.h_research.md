# Research: sources/bpf-next/drivers/net/ethernet/mediatek/mtk_eth_soc.h

Source group: `group-002547-a7ba5f5137ef`
Grouped report: `Docs/researches/groups/group-002547-a7ba5f5137ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_eth_soc.h`
- Purpose: central hardware contract for the MediaTek Ethernet driver family, defining register offsets, descriptor formats, SoC capability bitmaps, core state structs, and cross-file helper APIs.
- Important symbols/config: large register/mask catalog for FE/PDMA/QDMA/GDMA/PSE/MAC/TRGMII/XMAC/ETHSYS blocks; DMA descriptor structs `mtk_{rx,tx}_dma{,_v2}`; runtime state structs `mtk_eth`, `mtk_mac`, `mtk_{tx,rx}_ring`, `mtk_hw_stats`, `mtk_soc_data`; SoC capability macros such as `MT7622_CAPS`, `MT7988_CAPS`, and required clock bitmaps.
- Dependencies: pulls in Linux networking, DMA, phylink, DIM, BPF/XDP, page-pool, and the PPE API via `mtk_ppe.h`; many macros depend on an in-scope `eth->soc` or `ppe->eth->soc`.
- Integration role: shared by PPE offload, WED acceleration, DMA datapath, phylink/mac handling, and TC offload entrypoints declared at the end of the header.
- Risks/study notes: many macros are version- and context-sensitive, including descriptor field encoders that reference `eth->soc`; packed/aligned descriptor structs are ABI-critical; SoC capability composition is easy to misread because mux/path bits and transport bits are mixed into the same bitmap.
