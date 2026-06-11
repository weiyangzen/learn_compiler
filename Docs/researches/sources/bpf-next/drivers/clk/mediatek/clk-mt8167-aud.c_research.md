# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8167-aud.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8167-aud.c`
Purpose: exposes MT8167 audio subsystem gate clocks. Important symbols/config: a single `aud_cg_regs` bank at offset 0 uses `mtk_clk_gate_ops_no_setclr`; `aud_clks[]` gates AFE, I2S, 22/24 MHz audio roots, APLL tuners, HDMI/SPDIF, and ADC/DAC/TML functions; `aud_desc` is handed to `mtk_clk_simple_probe` via compatible `mediatek,mt8167-audsys`. Dependencies/integration: parent names such as `i2s_infra_bck`, `rg_aud_engen1`, `apll12_div4` come from the MT8167 top clock driver. Risks/study notes: since all gates share a read/modify/write register with no set/clear offsets, concurrency correctness depends on the common clock framework helper implementation.
