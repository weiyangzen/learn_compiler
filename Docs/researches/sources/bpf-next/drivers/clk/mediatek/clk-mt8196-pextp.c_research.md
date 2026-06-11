# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8196-pextp.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-pextp.c`
- Purpose: MT8196 PCIe transmit-phy/config clock provider with reset-controller integration for one-port and two-port variants.
- Key symbols/config: `pext_clks[]` and `pext1_clks[]`, reset-bank description via `mtk_clk_rst_desc`, and DT reset ID remapping arrays (`pext_rst_idx_map`, `pext1_rst_idx_map`).
- Integration/deps/risks: OF-based `mtk_clk_simple_probe`; depends on both clock and reset dt-bindings plus `reset.h`. Reset index mapping is the highest-risk part, followed by cross-driver parent-name coupling (`tl`, `tl_p1`, `ufs_pexpt0_mem_sub`, `pextp1_usb_axi`).
