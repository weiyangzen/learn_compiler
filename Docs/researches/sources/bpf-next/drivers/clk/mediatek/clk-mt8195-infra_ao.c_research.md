# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8195-infra_ao.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8195-infra_ao.c`
Purpose: large MT8195 always-on infrastructure clock/reset provider. Important symbols: five gate banks, critical-clock flags on security, device APC, power MCU, and main peripheral bus clocks; `infra_ao_rst_desc` using `MTK_RST_SET_CLR` with sparse index remap. Dependencies/integration: DT compatible `mediatek,mt8195-infracfg_ao`, many top parents (`top_axi`, `top_pwm`, `top_tl`, `top_ufs*`, etc.), generic simple probe/remove. Risks/study notes: this is one of the main SoC integration files; comments explicitly document clocks that firmware/ATF depends on, so critical-flag changes would be dangerous.
