# Research: sources/bpf-next/sound/soc/atmel/mchp-pdmc.c

Source group: `group-004267-0dc039a099ea`
Grouped report: `Docs/researches/groups/group-004267-0dc039a099ea_research.md`

## `sources/bpf-next/sound/soc/atmel/mchp-pdmc.c`
- Purpose: ALSA SoC capture-only driver for the Microchip Pulse Density Microphone Controller, including PDM mic routing, oversampling/SINC filter control, DMA burst sizing, and a startup noise workaround.
- Important symbols: `struct mchp_pdmc` stores mic topology, filter settings, clock handles, runtime PM state, and `busy_stream`; mixer controls expose `Audio Filter`, `SINC Filter Order`, and custom channel-map controls over `mchp_pdmc_std_chmaps`.
- Dependencies/integration: relies on DT properties `microchip,mic-pos` and optional `microchip,startup-delay-us`; uses `regmap`, `pm_runtime`, DMAengine PCM with a `.process` callback that clears the channel index in captured samples.
- Risks: `busy_stream` is set in `hw_params` and never visibly cleared on stop/hw_free, so user controls may become permanently `-EBUSY` after first stream setup; `mchp_pdmc_chmap_ctl_put()` mutates the static global `mchp_pdmc_std_chmaps`, so channel maps are shared across instances/substreams; error exits after `atomic_set(&dd->busy_stream, 1)` do not restore the old state.
- Study notes: the device can dynamically map microphones by data pin and clock edge into ALSA channel positions, and the 50/150 ms noise workaround is explicitly tied to microphone power-up latency rather than controller timing.
