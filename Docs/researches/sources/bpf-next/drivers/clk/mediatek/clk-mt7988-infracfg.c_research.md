# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt7988-infracfg.c

Source group: `group-001108-b1ca38f2a5a4`
Grouped report: `Docs/researches/groups/group-001108-b1ca38f2a5a4_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt7988-infracfg.c`
- Purpose: MT7988 infracfg driver with many local muxes, four gate banks, and a set/clear reset controller.
- Important symbols/config: `infra_muxes[]` covers UART/SPI/PWM and four PCIe TL mux outputs; `infra_clks[]` is large and split into `INFRA0`..`INFRA3`; `infra_rst_desc` maps reset bits using `MT7988_INFRA_RST*_SET_OFFSET` and sparse `infra_idx_map`.
- Dependencies/integration: Exported through `infra_desc` using `mtk_clk_simple_probe`; critical gates are flagged for DRAMC, debug ACK, NFI HCK, SPI0 HCK, RTC, USB frame counters, etc.
- Risks: Some parent strings chain through other infra clocks, e.g. `infra_pcie_peri_ck_26m_ck_p2` uses another gated clock as parent; ordering and enable dependency matter. The PCIe clock tree is especially mux-heavy and easy to misread.
- Study notes: This is the richest infracfg file in the set; study it alongside the MT7988 topckgen file to reconstruct the full peripheral routing graph.
