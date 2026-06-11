# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8365-mm.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8365-mm.c`
- Purpose: MT8365 multimedia gate provider for MDP, DISP, DSI, DPI, SMI, and related image/display plumbing.
- Key symbols/config: two gate banks and a broad `mm_clks[]`; parents include `mm_sel`, `dpi0_sel`, `vpll_dpix`, `lvdstx_dig_cts`, and `dsi0_lntc_dsick`.
- Integration/deps/risks: platform-ID based `mtk_clk_pdev_probe`; heavily coupled to `clk-mt8365.c` fixed roots and mux outputs. This is the main place to study leaf multimedia naming on MT8365.
