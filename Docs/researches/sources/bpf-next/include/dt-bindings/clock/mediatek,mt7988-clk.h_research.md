# Research: sources/bpf-next/include/dt-bindings/clock/mediatek,mt7988-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt7988-clk.h`
Purpose: DT clock ID catalog for MediaTek MT7988, split by provider block (`APMIXEDSYS`, `TOPCKGEN`, `MCUSYS`, `INFRACFG_AO`, `INFRACFG`, `ETHDMA`, `SGMIISYS_*`, `ETHWARP`, `XFIPLL`). Important symbols are flat numeric IDs like `CLK_TOP_NETSYS_SEL`, `CLK_INFRA_USB_XHCI`, and per-block count sentinels such as `CLK_ETHDMA_NR_CLK`.
Dependencies/integration: consumed by DT nodes and MT7988 clock drivers that index muxes, gates, PLL outputs, and Ethernet/PCIe/USB fabrics by integer ID. Risks/study notes: IDs are block-local, not globally unique; sections with similar names (`*_SEL`, `*_CK`, `*_EN`) distinguish mux outputs vs gateable leaf clocks, so mixing them would misaddress driver tables.
