# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8365-apu.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8365-apu.c`
- Purpose: MT8365 APU leaf gate driver.
- Key symbols/config: one set/clear register bank, six simple gates, and parents from top/infra clocks (`ifr_apu_axi`, `apu_sel`, `apu_if_sel`, `clk26m`).
- Integration/deps/risks: OF-simple provider via `mtk_clk_simple_probe`. Mostly low risk; the important part is cross-file parent linkage to the MT8365 main clock driver.
