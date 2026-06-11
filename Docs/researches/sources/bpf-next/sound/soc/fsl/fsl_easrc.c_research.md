# Research: sources/bpf-next/sound/soc/fsl/fsl_easrc.c

Source group: `group-004353-e05e800aaf80`
Grouped report: `Docs/researches/groups/group-004353-e05e800aaf80_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_easrc.c`
- Purpose: main ASoC driver for NXP eASRC hardware. It exposes a PCM DAI, ALSA controls for dither/IEC958 metadata, and a mem2mem conversion backend through shared `fsl_asrc` hooks.
- Important symbols/config: `FSL_EASRC_FORMATS`; IEC958 control handlers (`fsl_easrc_iec958_*`, `fsl_easrc_get/set_reg`); resampler/prefilter programming (`fsl_easrc_set_rs_ratio`, `fsl_easrc_resampler_config`, `fsl_easrc_prefilter_config`); context/slot allocation (`fsl_easrc_request_context`, `fsl_easrc_config_slot`, `fsl_easrc_release_slot`); runtime PM reload path (`fsl_easrc_runtime_resume`) that restores firmware-derived coefficient RAM.
- Dependencies/integration: heavily regmap-driven; depends on firmware blob layout from `fsl_easrc.h`; plugs into ALSA SoC as both `fsl-easrc-dai` and shared `fsl_asrc_component`; uses runtime PM, DMA slave channels named like `ctx0_rx`, and OF properties `fsl,asrc-rate`, `fsl,asrc-format`, `firmware-name`.
- Risks/study notes: firmware parsing trusts in-memory blob structure with no visible size/sanity validation beyond presence; several coefficient paths reinterpret `u64` as `u32 *`, so endianness/layout assumptions matter; `hw_params()` requests a context before later configuration steps and visible failure paths do not explicitly unwind it; stop logic polls/flushes FIFOs in a retry loop, so hang timing is hardware-sensitive.
