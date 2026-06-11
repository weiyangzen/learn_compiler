# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6735-apmixedsys.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6735-apmixedsys.c`
MT6735 PLL provider defining register offsets explicitly (`ARMPLL_CON0`, `MAINPLL_CON1`, etc.) and building `apmixedsys_plls[]` with a local `PLL` macro. It uses devm-managed clock-data allocation and a devm clock provider, which is cleaner than older patterns; main study note is the SoC-local register naming and the direct mapping from datasheet offsets to `mtk_pll_data`.
