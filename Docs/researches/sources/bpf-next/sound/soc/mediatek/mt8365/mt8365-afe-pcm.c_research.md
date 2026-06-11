# Research: sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-afe-pcm.c

Source group: `group-004374-c83337696490`
Grouped report: `Docs/researches/groups/group-004374-c83337696490_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-afe-pcm.c`
- Purpose: main MT8365 AFE platform driver. It provides probe/remove, IRQ handling, suspend/resume register backup, FE DAI operations, hostless/hw-gain DAI support, memif/IRQ metadata, and a large DAPM routing graph.
- Important symbols/configuration: `mt8365_afe_backup_list[]` defines the suspend register save set; `mt8365_afe_hardware` and `mt8365_hostless_hardware` define PCM constraints; `mt8365_afe_fs_rates[]` maps ALSA sample rates to hardware FS codes; `memif_data[]` describes each memory interface register layout; `irq_data[]` and `memif_specified_irqs[]` bind memifs to MCU IRQ lines.
- FE flow: startup stores `substream`, applies hardware constraints, and enables the main clock. `hw_params` optionally configures channel merge (`CM1` for `VUL2`, `CM2` for `TDM_IN`), chooses SRAM or generic DMA pages, programs buffer base/end, mono mode, and FS fields. `prepare` programs sample width/HD alignment and routes IRQs to MCU. `trigger` enables/disables channel merge around start/stop before delegating to `mtk_afe_fe_trigger()`.
- Channel-merge support is substantial: `mt8365_afe_cm2_mux_conn()`, `mt8365_afe_get_cm_update_cnt()`, and `mt8365_afe_configure_cm()` compute interconnect sources and update counters based on channels and clock groups.
- Probe path: allocates `mtk_base_afe` plus `mt8365_afe_private`, maps MMIO and optional SRAM, initializes clocks and regmap, requests IRQ, registers sub-DAIs via callback table, combines them, installs memif/IRQ metadata, enables runtime PM, forces top AFE gate on for DAPM register access, sets `top_audio_sel` parent to `clk26m`, registers the component, and applies initial 24-bit interconnect defaults.
- Dependencies: heavily depends on common Mediatek AFE framework (`mtk-base-afe`, `mtk-afe-platform-driver`, `mtk-afe-fe-dai`) plus local clock/common/register headers and ALSA DAPM/PCM infrastructure.
- Integration role: this file is the hub that binds all other MT8365 pieces into a working ALSA SoC platform device.
- Risks: `mCM2Input` is a global static rather than per-device state, so multiple instances would share mux selection. Some functions return plain `-1` instead of standard errno values. Runtime suspend/resume helpers are stubbed while higher-level wrappers still manipulate `afe->suspended`, so PM behavior is minimal. `hw_params` hardcodes `base_end_offset` to `4` for `TDM_IN` and `8` otherwise, so memif register layout assumptions are embedded here rather than in `memif_data`.
- Study notes: read this file in layers: probe/setup, memif descriptors, FE ops, IRQ handler, then DAPM widgets/routes. The DAPM section documents the logical audio graph more clearly than raw register tables do.
