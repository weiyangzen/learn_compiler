# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8192-aud.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-aud.c`
Purpose: audio subsystem gate provider plus population of child OF devices. Important symbols: three no-setclr gate banks, `aud_clks`, and custom probe/remove wrapping `mtk_clk_simple_probe/remove` with `devm_of_platform_populate` / `of_platform_depopulate`. Dependencies/integration: DT compatible `mediatek,mt8192-audsys`, parents such as `audio_sel`, `audio_h_sel`, `aud_engen*`. Risks/study notes: unlike most leaf gate drivers, this one actively instantiates children; failure after simple probe triggers explicit rollback.
