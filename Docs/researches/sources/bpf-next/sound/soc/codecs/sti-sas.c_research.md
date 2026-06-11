# Research: sources/bpf-next/sound/soc/codecs/sti-sas.c

Source group: `group-004321-683f689c21d5`
Grouped report: `Docs/researches/groups/group-004321-683f689c21d5_research.md`

## `sources/bpf-next/sound/soc/codecs/sti-sas.c`
- Purpose: ASoC codec wrapper for STMicroelectronics SAS audio hardware, covering one SPDIF output path and one analog DAC path backed by syscon registers.
- Key symbols: `STIH407_AUDIO_GLUE_CTRL`, `STIH407_AUDIO_DAC_CTRL`, custom regmap accessors `sti_sas_read_reg()`/`sti_sas_write_reg()`, `sti_sas_init_sas_registers()`, `sti_sas_prepare()` MCLK:FS checks, SPDIF trigger gating in `sti_sas_spdif_trigger()`.
- Dependencies: syscon regmap lookup, custom `devm_regmap_init()` bus-less regmap, ASoC DAPM widgets/routes, DT compatible `"st,stih407-sas-codec"`.
- Integration role: platform codec driver that bridges SoC sysconf registers into an ASoC component with two DAIs.
- Risks: `sti_sas_prepare()` divides stored `mclk` by runtime rate and assumes `set_sysclk()` ran first; unset clocks leave `mclk == 0` and force failure. The analog DAI ops pointer is patched at probe time through global `sti_sas_dai[]`, so this file assumes a single probe-time configuration model.
- Study notes: the unusual part is the “virtual” regmap over syscon rather than direct I2C/SPI hardware, plus explicit clock-ratio validation before stream start.
