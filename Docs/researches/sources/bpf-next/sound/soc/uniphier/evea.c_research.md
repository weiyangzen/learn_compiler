# Research: sources/bpf-next/sound/soc/uniphier/evea.c

Source group: `group-004401-5b016fbaa2fb`
Grouped report: `Docs/researches/groups/group-004401-5b016fbaa2fb_research.md`

## `sources/bpf-next/sound/soc/uniphier/evea.c`
- Purpose: codec driver for the UniPhier EVEA ADC/DAC block, exposing three DAIs, DAPM widgets/routes, custom power sequencing, and switch controls for line/headphone paths.
- Important symbols: `struct evea_priv` stores clocks, resets, regmap, and software switch states; `evea_set_power_state_on/off()` perform power/reset sequencing; `evea_update_switch_{lin,lo,hp}()` manipulate codec registers based on ALSA controls; `soc_codec_evea` and `soc_dai_evea[]` register the component/DAIs.
- Dependencies/integration: uses regmap MMIO, clock/reset framework, ALSA component/DAPM/control APIs. Intended to pair with a machine/CPU DAI that routes streams to `"evea-line1"`, `"evea-hp1"`, `"evea-lo2"`.
- Risks: switch state lives in software and is replayed on resume; any missed register bit or reset ordering issue can desynchronize visible control state from hardware. Probe enables clocks/resets before acquiring `rst_adamv`, because the comment says ADAMV hangs if EXIV reset is asserted.
- Study notes: this is a good example of a codec driver that uses DAPM mostly for topology while relying on explicit regmap writes for analog power behavior.
