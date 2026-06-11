# Research: sources/bpf-next/include/dt-bindings/clock/mediatek,mt8365-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt8365-clk.h`
Purpose: MT8365 clock binding set covering PLL outputs and muxes plus infra, audio, MIPI CSI PHY, MCU, GPU, multimedia, image, video, and APU domains. Important symbols include `CLK_TOP_*` for both source clocks and selectors, `CLK_IFR_*` for infra gates, and many `*_NR_CLK` sentinels.
Dependencies/integration: consumed by DT clock consumers and provider drivers that must map these IDs onto top-level muxes and subsystem gates. Risks/study notes: names distinguish source clocks (`*_D2`, `*_D4`) from selects (`*_SEL`) and gate bits (`*_EN`/domain-local names); APU, audio, and camera sections are separate providers, so cross-provider numeric reuse is expected.
