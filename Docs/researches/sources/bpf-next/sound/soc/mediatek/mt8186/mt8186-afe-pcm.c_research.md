# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-pcm.c

Source group: `group-004366-e0cf0edb20ba`
Grouped report: `Docs/researches/groups/group-004366-e0cf0edb20ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-pcm.c`
- Purpose: main MT8186 AFE platform driver: memif FE DAIs, regmap setup, IRQ handling, runtime PM, DAPM wiring for memifs/channel-merge, and platform probe.
- Important symbols/config: `mt8186_afe_hardware`; FE ops (`startup`, `hw_params`, `prepare`, `trigger`); huge `memif_data[]` and `irq_data[]` tables that bind logical memifs/IRQs to concrete registers and bitfields; `mt8186_afe_regmap_config`; `mt8186_afe_pcm_dev_probe()`.
- Dependencies: common MediaTek AFE framework (`mtk-afe-platform-driver.h`, `mtk-afe-fe-dai.h`), regmap, runtime PM, reset control, reserved memory, platform IRQs, and many register/interconnect macros from visible headers.
- Integration role: this is the driver spine. It instantiates the device, binds all sub-DAIs, owns regmap/runtime state, exposes ALSA component registration, and translates stream lifecycle events into memif/IRQ programming.
- Risks: `mt8186_afe_irq_handler()` returns a negative `ret` in one error path despite `irqreturn_t`; runtime resume does not unwind clocks if `mt8186_afe_enable_cgs()` fails; the comment says dynamic IRQ allocation but all visible memifs are preassigned `const_irq = 1`; the volatility list is long and hand-maintained, so omissions can create stale regcache behavior.
- Study notes: this file is easiest to read in layers: FE stream ops, user kcontrols, DAPM topology, memif metadata tables, regmap policy, IRQ handler, runtime PM, then probe/registration.
