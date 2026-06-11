# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8516.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8516.c`
- Purpose: main MT8516 clock controller, defining fixed roots, factor clocks, top and infra muxes, audio dividers, and many top-level gate banks.
- Key symbols/config: `fixed_clks[]`, `top_divs[]`, extensive parent tables, `top_muxes[]`, `ifr_muxes[]`, `top_adj_divs[]`, and `top_clks[]`; descriptors expose `topckgen` and `infracfg`.
- Integration/deps/risks: this is the backbone provider for MT8516 leaf drivers including audsys. Many mux tables use `clk_null` placeholders, so selector legality is hardware-defined rather than obvious from the code; audio-clock debugging especially requires tracing mux -> divider -> gate chains here.
