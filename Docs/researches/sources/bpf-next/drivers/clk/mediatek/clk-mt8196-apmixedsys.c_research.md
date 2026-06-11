# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8196-apmixedsys.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-apmixedsys.c`
- Purpose: MT8196 root PLL provider for two APMIXED domains: the main block and GP2.
- Key symbols/config: `PLL_FENC` macro builds `mtk_pll_data` with fence-status tracking, shared enable registers (`PLLEN_ALL*`), and per-PLL status bits; `apmixed_plls[]` and `apmixed2_plls[]` are wrapped by `mtk_pll_desc`.
- Integration/deps/risks: custom probe allocates a onecell provider, registers PLLs, and exports them through OF. This is foundational infrastructure; any bad offset, fence bit, or `PLL_AO` flag here destabilizes the entire MT8196 clock tree.
