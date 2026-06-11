# Research: sources/bpf-next/sound/soc/codecs/rt1320-sdw.c

Source group: `group-004304-856d44068a04`
Grouped report: `Docs/researches/groups/group-004304-856d44068a04_research.md`

## `sources/bpf-next/sound/soc/codecs/rt1320-sdw.c`
- Purpose: large SDCA SoundWire driver for RT1320/RT1321 combo amp+DMIC device, covering attach-time preset sequences, DSP firmware/patch/RAE loading, calibration (`R0`, `T0`, inverse-Rs), SDCA controls, multi-port capture, and runtime PM.
- Important symbols/config: multiple blind-write tables (`rt1320_blind_write`, `rt1320_vc_blind_write`, `rt1321_blind_write`) select silicon/version-specific presets; `rt1320_data_rw()` abstracts BRA vs control-word transfers; `rt1320_fw_param_protocol()` and related helpers implement DSP FW parameter RPC; `rt1320_dspfw_load_code()`, `rt1320_load_mcu_patch()`, and `rt1320_rae_load()` consume firmware files chosen from DMI or device properties; `rt1320_sdw_hw_params()` maps AIF1 to playback/capture ports 1/4 and AIF2 to DMIC capture on port 8/10 or 8 depending on device ID.
- Dependencies/integration: depends on `rt1320-sdw.h`, `rt-sdw-common.h`, SDW core including BPT/BRA support, ALSA SoC controls/DAPM, firmware loading, DMI, runtime PM, and an MBQ regmap for 16-bit FU volume controls; component probe reapplies DT-provided temperature/R0 calibration when hardware is already initialized.
- Risks: this is stateful and timing-sensitive code with many unchecked writes, busy-wait loops, and firmware-side assumptions; DMI-derived firmware filenames are fragile; many operations only proceed when DAPM bias is `OFF`, so user control behavior depends on power state; firmware parsers trust on-disk structure heavily and only partially validate ranges/content.
- Study notes: the driver effectively combines transport driver, DSP loader, calibration tool, and mixer implementation. The important mental model is two regmaps (`regmap` 8-bit SDCA/vendor, `mbq_regmap` 16-bit volume controls), silicon-version branches (`RT1320_VA/VB/VC`, `RT1321`), and explicit PDE power transitions around most FW/calibration operations.
