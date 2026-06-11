# Research: sources/bpf-next/sound/soc/meson/axg-tdm-interface.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/axg-tdm-interface.c`
- Purpose: Generic TDM backend interface driver that owns pad/loopback DAIs, slot-mask validation, sysclk/format handling, clock generation, and stream lifecycle.
- Important symbols: `axg_tdm_set_tdm_slots()` rewrites DAI stream channel/format capabilities based on masks and slot width; `axg_tdm_iface_set_sclk/lrclk()` derive and phase-align clocks; `axg_tdm_iface_trigger()` starts/stops attached formatter streams.
- Dependencies/integration: Consumed by machine drivers like `axg-card.c`; depends on `axg_tdm_stream` helpers from `axg-tdm.h` and ALSA DAI clock/format APIs.
- Risks/study notes: Format support is split by frame style and clock-master mode; only `BP_FP` and `BC_FC` are accepted. `iface->rate` is stored for component-wide symmetry, so simultaneous streams rely on correct ordering of startup/hw_params across DAIs.
