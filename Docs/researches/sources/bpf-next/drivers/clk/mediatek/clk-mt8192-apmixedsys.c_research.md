# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8192-apmixedsys.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-apmixedsys.c`
Purpose: MT8192 analog mixed-signal clock provider registering PLLs with frequency-hopping support plus a single `mipid26m` gate. Important symbols: PLL helper macros `PLL/PLL_B`, `plls[]`, FH definitions in `pllfhs[]`, and manual probe/remove registering `pllfhs` then gates then clock provider. Dependencies/integration: DT compatible `mediatek,mt8192-apmixedsys`, uses `clk-pll`, `clk-pllfh`, and `fhctl_parse_dt("mediatek,mt8192-fhctl", ...)`. Risks/study notes: PLL register descriptions are ABI-critical; note that `platform_set_drvdata()` is never called in probe even though remove fetches it, which is a visible lifecycle bug risk.
