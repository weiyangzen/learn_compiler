# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8186-infra_ao.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8186-infra_ao.c`
Purpose: major always-on infrastructure clock and reset driver for MT8186. Important symbols/config: four gate banks (`infra_ao0..3`) cover PMIC, SCP, SEJ, timers, I2C, PWM, UART, DMA, USB/SSUSB, DXCC, CCIF, SPI, MSDC, SSPM, flashif, and more; many clocks are explicitly marked `CLK_IS_CRITICAL` for SCP/SSPM/security/DVFS paths; `infra_ao_rst_desc` adds a set/clear reset controller with an index map for thermal/PTP resets. Dependencies/integration: bound to `mediatek,mt8186-infracfg_ao` via `mtk_clk_simple_probe`; depends on top-level source clocks like `top_axi`, `top_i2c`, `top_sspm`, `top_dxcc`. Risks/study notes: this file mixes ordinary peripheral gates with security and always-on CPU-co-processor infrastructure, so critical flags matter; there is also a formatting oddity before `GATE_INFRA_AO3_FLAGS` that is cosmetic but worth noting during cleanup.
