# Research: sources/bpf-next/sound/soc/bcm/cygnus-ssp.c

Source group: `group-004268-a771cc51d1c8`
Grouped report: `Docs/researches/groups/group-004268-a771cc51d1c8_research.md`

## `sources/bpf-next/sound/soc/bcm/cygnus-ssp.c`
- Purpose: main Cygnus SSP/SPDIF CPU-DAI driver; parses DT child ports, configures port/MMIO state, manages clocks/PLL selection, and enables/disables playback or capture datapaths.
- Key symbols/config: `INIT_SSP_REGS()` and `pll_predef_mclk[]` map logical ports and supported MCLK outputs; major control paths are `audio_ssp_init_portregs()`, `cygnus_ssp_set_fmt()`, `cygnus_ssp_hw_params()`, `cygnus_set_dai_tdm_slot()`, `cygnus_ssp_set_sysclk()`, and `cygnus_ssp_trigger()`.
- Integration/risks/study: registers DAIs via `devm_snd_soc_register_component()`, then hands PCM work to `cygnus_soc_platform_register()`; depends on `cygnus-ssp.h`, MMIO resources `"aud"`/`"i2s_in"`, platform IRQ, child `reg` values `0..3`, and named clocks `ch%d_audio`. `audio_ssp_init_portregs()` return is ignored, global `active_ports` is bookkeeping only, and port/clock behavior is tightly coupled to child-node ordering and `reg` values.
