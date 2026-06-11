# Research: sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-pcm.c

Source group: `group-004371-27ea7cf99c5b`
Grouped report: `Docs/researches/groups/group-004371-27ea7cf99c5b_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8192/mt8192-afe-pcm.c`
- This is the platform-driver root for MT8192 audio: defines FE DAI capabilities, DAPM graph for MEMIF endpoints, MEMIF/IRQ metadata tables, regmap volatility rules, IRQ handling, runtime PM, and probe/remove flow.
- Important symbols: `mt8192_memif_dai_driver[]` declares the user-visible FE streams; `memif_data[]` and `irq_data[]` map logical endpoints to hardware registers; `mt8192_afe_runtime_resume()` restores clocks/regcache and enables AFE; `mt8192_afe_pcm_dev_probe()` wires everything together and registers the component.
- Dependencies: Mediatek common AFE framework (`mtk_afe_*` helpers), runtime PM, reset controller, reserved memory, regmap syscon attachment, and the local clock/GPIO/control/DAI helpers.
- Integration role: all other files plug into this one. Probe allocates `struct mtk_base_afe`, calls `mt8192_init_clock()`, registers each DAI block, combines sub-DAIs, and exposes the final ALSA SoC component.
- Risks: `mt8192_afe_pcm_dev_remove()` can double-hit clock disable paths because runtime suspend already disables clocks; regcache sync return value is ignored on resume; the IRQ handler logs an error even for some “no active MCU IRQ” cases and then clears status; the very large `memif_data[]`/`irq_data[]` tables are correctness-critical and hard to audit.
- Study note: `mt8192_is_volatile_reg()` is essential to regcache behavior because many monitor/current-pointer registers must not be cached while power is off.
