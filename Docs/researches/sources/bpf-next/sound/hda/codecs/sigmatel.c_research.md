# Research: sources/bpf-next/sound/hda/codecs/sigmatel.c

Source group: `group-004224-8271e444654e`
Grouped report: `Docs/researches/groups/group-004224-8271e444654e_research.md`

## `sources/bpf-next/sound/hda/codecs/sigmatel.c`
- Purpose: legacy HDA codec driver for many IDT/SigmaTel families (`STAC9200/9205/922x/925x/927x/9872/92HD71/73/83/95`). It layers model-specific pin/GPIO/fixup logic on top of the generic HDA parser/runtime.
- Important symbols: `struct sigmatel_spec` is the central per-codec state, extending `hda_gen_spec` with GPIO/EAPD, mute/mic LED, power-map, ADC power gating, analog loopback, beep, and SPDIF mux state. `stac_parse_auto_config()` wires parser hooks, optional loopback/beep/SPDIF controls, and jack power-map setup.
- Probe architecture: `stac_probe()` dispatches by `driver_data` into per-family probe helpers such as `probe_stac92hd73xx()` and `probe_stac9205()`. Each helper seeds defaults, picks/apply fixups, adds init verbs, calls `stac_parse_auto_config()`, then finishes probe-time fixups.
- Fixup model: the file is dominated by `hda_fixup`, `hda_model_fixup`, `hda_quirk`, and `hda_pintbl` tables. The important pattern is `PRE_PROBE` for pin/GPIO/spec mutation and `PROBE` for verb application; many entries are chained, so behavior is often composed from several fixups.
- Runtime hooks: `stac_playback_pcm_hook()` and `stac_capture_pcm_hook()` add stream delays and explicit ADC power transitions. `stac_update_outputs()` integrates generic automute with GPIO mute/EAPD handling. `stac_setup_gpio()` enables mute LED and mic-mute LED plumbing.
- Dependencies/integration: heavily uses `generic.h` parser/build logic (`snd_hda_gen_*`), jack callbacks (`snd_hda_jack_detect_enable_callback`), vendor verbs, and `auto_parser.c` pin parsing. Optional digital beep support depends on `CONFIG_SND_HDA_INPUT_BEEP`.
- Risks/study notes: behavior is table-driven and hardware-quirk-heavy; mistakes in quirk selection or chained fixup ordering can silently misroute pins or GPIOs. Vendor verbs like `0x7e7`, `0x7e0`, `0x7A*` are opaque and ABI-relevant. Power handling is subtle: LEDs, EAPD, jack-detect, and ADC powerdown all affect suspend/resume and stream-open timing.
