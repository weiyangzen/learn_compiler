# Research: sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-afe-pcm.c

Source group: `group-004373-f45daba91a09`
Grouped report: `Docs/researches/groups/group-004373-f45daba91a09_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-afe-pcm.c`
- Purpose: main MT8195 AFE platform driver. It owns the core `mtk_base_afe` instance, registers memif FE DAIs, large internal DAPM routing tables, memif/IRQ descriptors, regmap policy, runtime PM, and the platform probe/remove flow.
- Important symbols/config:
  - `mt8195_afe_hardware`: generic PCM limits for the AFE platform.
  - `mt8195_afe_rates`, `mt8195_afe_fs_timing()`: sample-rate to register encoding table.
  - `mt8195_memif_fs()` / `mt8195_irq_fs()`: memif/IRQ timing selection, with ETDM-specific overrides for `DL10`, `UL8`, `UL3`.
  - `mt8195_afe_channel_merge`, `mt8195_afe_found_cm()`, `mt8195_afe_config_cm()`, `mt8195_afe_enable_cm()`: channel-merge hardware used for selected uplink memifs (`UL9`, `UL2`, `UL10`).
  - `mt8195_memif_dai_driver[]`: FE DAI definitions for `DL*`/`UL*`.
  - `mt8195_memif_widgets[]`, `mt8195_memif_routes[]`, `mt8195_memif_controls[]`: the internal audio crossbar, muxes, and timing-selection controls exposed to ALSA.
  - `memif_data[]`: per-memif register layout, enable bits, FS fields, channel count fields, MSB address fields.
  - `irq_data_array[]` and `mt8195_afe_memif_const_irqs[]`: static IRQ topology for each memif.
  - `mt8195_afe_irq_handler()`: dispatches period elapsed callbacks by reading AFE IRQ status and clearing ASYS/AFE IRQ banks separately.
  - `mt8195_afe_pcm_dev_probe()`: full bring-up sequence including reserved memory, DMA mask, clock init, reset, memif/irq population, sub-DAI registration, runtime PM, regmap init, register patches/defaults, and component registration.
- Dependencies:
  - Shared MediaTek AFE helpers from `../common/mtk-afe-platform-driver.h` and `../common/mtk-afe-fe-dai.h`.
  - MT8195-specific clock helpers (`mt8195-afe-clk.h`) and register macros (`mt8195-reg.h`).
  - Sub-DAI registration callbacks from `mt8195-dai-adda.c`, `mt8195-dai-etdm.c`, `mt8195-dai-pcm.c`.
- Integration role: this is the hub file. Other MT8195 DAI files contribute sub-DAIs, but this file creates the top-level component, common memif plumbing, IRQ mapping, and the internal routing namespace (`Ixxx`/`Oxxx`) that the sub-DAIs connect to.
- Risks:
  - DAPM widgets/routes and mixer tables are massive and string/bit-position driven; small edits can silently break routing.
  - `DL8`/`DL10` have paired-clock prepare/enable ordering with `udelay(1)`; fragile if reused incorrectly.
  - Runtime PM depends on the large `mt8195_is_volatile_reg()` list being correct; cache/restore bugs are possible if a register is misclassified.
  - Static memif-to-IRQ mapping and hardcoded defaults make porting/revision support sensitive to SoC register changes.
- Study notes:
  - Start from `probe()`, then `memif_data[]`, then `mt8195_memif_dai_driver[]`, then the DAPM route graph.
  - The `Ixxx` nodes are internal sources, `Oxxx` nodes are internal sinks/mixers, and the BE DAI files attach to that namespace.
