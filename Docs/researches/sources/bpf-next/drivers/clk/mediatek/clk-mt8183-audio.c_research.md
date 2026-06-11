# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8183-audio.c

Source group: `group-001109-5d81483a60b6`
Grouped report: `Docs/researches/groups/group-001109-5d81483a60b6_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8183-audio.c`
Purpose: gate driver for MT8183 audio subsystem clocks, plus child-device population. Important symbols/config: `audio0_cg_regs`/`audio1_cg_regs` use `no_setclr`; `audio_clks[]` covers AFE, APLL tuners, TDM, ADC/DAC, I2S1-4, and an ADDA6 ADC gate; `clk_mt8183_audio_probe()` runs `mtk_clk_simple_probe()` then `devm_of_platform_populate()`, with matching depopulate on remove. Dependencies/integration: depends on top clock parents like `audio_sel`, `aud_eng1_sel`, `apll12_divb`; also expects subordinate OF children under the audio node. Risks/study notes: population of child devices is the unique behavior here; a probe failure after clock registration triggers explicit rollback.
