# Research: sources/bpf-next/sound/soc/codecs/dmic.c

Source group: `group-004286-fbbc88e7fc6e`
Grouped report: `Docs/researches/groups/group-004286-fbbc88e7fc6e_research.md`

## `sources/bpf-next/sound/soc/codecs/dmic.c`
- Generic platform “digital mic codec” that exposes only a capture DAI plus minimal DAPM power sequencing around an optional enable GPIO and optional `vref` regulator.
- Important symbols: `struct dmic` stores `gpio_en`, `vref`, and delay settings; `dmic_aif_event()` powers the mic on `POST_PMU` and off on `POST_PMD`; `dmic_daiops_trigger()` inserts a stop-time mode-switch delay.
- Dependencies/integration: platform driver `dmic-codec`, OF match `dmic-codec`, optional DT properties `num-channels`, `wakeup-delay-ms`, `modeswitch-delay-ms`, plus module params `wakeup_delay`/`modeswitch_delay` that override firmware values.
- Risks/study notes: capture rates are declared continuous and formats include DSD variants, so real capability checking is delegated elsewhere; shutdown delay uses `mdelay()` in trigger context; `modeswitch_delay` is clamped to `MAX_MODESWITCH_DELAY` but wakeup delay is not.
