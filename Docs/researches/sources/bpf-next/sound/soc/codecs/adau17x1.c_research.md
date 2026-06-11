# Research: sources/bpf-next/sound/soc/codecs/adau17x1.c

Source group: `group-004270-61681f53b309`
Grouped report: `Docs/researches/groups/group-004270-61681f53b309_research.md`

## `sources/bpf-next/sound/soc/codecs/adau17x1.c`
Purpose: shared implementation for ADAU1x61/ADAU1x81 codecs: common controls, DAPM widgets/routes, PLL/sysclk/DAI/TDM logic, DSP routing, SigmaDSP firmware setup, safeload support, probe/remove, and regmap helpers.

Important symbols/configuration: common ALSA controls for digital volumes, HPF, de-emphasis, boost, mic-bias mode; DAPM supplies for PLL/AIFCLK/MICBIAS/playback enables and DAC mode muxes; DSP bypass mux machinery (`adau17x1_dsp_mux_enum_{get,put}`) routing either DSP or direct TDM slot; type classifiers `adau17x1_has_dsp()`, `adau17x1_has_disused_dsp()`, `adau17x1_has_safeload()`; DAI ops implementing PLL config (`adau_calc_pll_cfg`), sysclk source changes, auto-PLL per rate family, `hw_params`, format setup, TDM slot mapping, and SigmaDSP startup constraints; `adau17x1_setup_firmware()` safely reloads DSP firmware on sample-rate changes; reg helpers mark SigmaDSP parameter/program spaces as readable/volatile/precious; `adau17x1_probe()` allocates `struct adau`, manages optional `mclk`, initializes SigmaDSP, and invokes optional transport `switch_mode()`.

Dependencies/integration: central dependency for `adau1761` and `adau1781`; also depends on `sigmadsp.h` and `adau-utils.h` for firmware and PLL calculations. The exported `adau17x1_dai_ops` is used directly by codec-specific DAI descriptors.

Risks: complex state machine around `clk_src`, TDM slots, and DSP bypass means call ordering matters. `adau17x1_set_dai_tdm_slot()` only accepts contiguous stereo-pair masks (`0x03`, `0x0c`, `0x30`, `0xc0`), so machine drivers must fit that model. `adau17x1_setup_firmware()` toggles DSP registers under DAPM mutex to avoid pops; changes here are high risk for runtime audio glitches.

Study notes: this file is the real backbone of the ADAU family. Read it before the per-chip files: it explains why those files mostly add analog topology and chip-local registers while sharing DSP/serial-port behavior.
