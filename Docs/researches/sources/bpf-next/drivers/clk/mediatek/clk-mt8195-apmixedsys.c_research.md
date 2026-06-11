# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8195-apmixedsys.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-apmixedsys.c`
Purpose: MT8195 analog mixed-signal/PLL provider with FHCTL-backed frequency hopping and one SSUSB26M gate. Important symbols: `plls[]` with many PLL types, `pllfhs[]`, `PLL` helper macro, manual probe/remove registration order. Dependencies/integration: DT compatible `mediatek,mt8195-apmixedsys`, `fhctl_parse_dt("mediatek,mt8195-fhctl", ...)`, common PLL/FHCTL helpers. Risks/study notes: like MT8192, probe sets drvdata before remove, so lifecycle is cleaner; PLL register tables remain the highest-risk ABI content.
