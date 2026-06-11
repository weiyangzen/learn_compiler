# Research: sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-afe-pcm.c

Source group: `group-004368-51eae34d2f80`
Grouped report: `Docs/researches/groups/group-004368-51eae34d2f80_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-afe-pcm.c`
- Purpose: top-level ALSA SoC platform driver for the MT8188 AFE. It defines memif/IRQ/register metadata, DAPM graph pieces for memory interfaces, runtime PM behavior, IRQ handling, regmap setup, device-tree parsing, and probe-time assembly of sub-DAIs.
- Important symbols: `mt8188_afe_rates[]` and `mt8188_afe_fs_timing()` translate sample rates to hardware FS codes; `memif_data[]` and `irq_data[]` are the key hardware description tables; `mt8188_afe_irq_handler()` dispatches `snd_pcm_period_elapsed`; `mt8188_afe_runtime_suspend()`/`resume()` manage regcache and clock state; `mt8188_afe_pcm_dev_probe()` wires everything together.
- Dependencies: ALSA PCM/SoC APIs, regmap, runtime PM, reset controller, reserved-memory/DMA setup, ARM SMC (`arm_smccc_smc`), syscon lookup, and MediaTek common AFE helpers such as `mtk_afe_combine_sub_dai`, `mtk_memif_set_enable`, and FE ops.
- Integration role: this is the entry point bound to `compatible = "mediatek,mt8188-afe"`. It allocates `struct mtk_base_afe`, initializes clocks before regmap, registers all DAI blocks via callback list, and registers the final ALSA component.
- Risks: large hard-coded routing/control tables are easy to desynchronize from register definitions. Many `regmap_update_bits()` and helper calls are not checked in noncritical paths. The interrupt handler relies on static `memif->irq_usage` mappings and manual clear-bit tables; any mismatch here breaks period interrupts. Runtime-PM bypass during initial regmap capture is subtle and easy to regress.
- Study notes: the memif FE trigger path programs memif enable, IRQ counter, IRQ FS, optional capture delay, then IRQ enable. `mt8188_afe_memif_const_irqs[]` shows the fixed memif-to-IRQ topology. `mt8188_is_volatile_reg()` is large because regcache must avoid stale reads from many monitor/current registers.
