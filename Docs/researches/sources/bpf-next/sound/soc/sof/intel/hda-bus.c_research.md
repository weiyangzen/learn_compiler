# Research: sources/bpf-next/sound/soc/sof/intel/hda-bus.c

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/hda-bus.c`
- Purpose: initializes and tears down the SOF-managed HD-audio bus abstraction, with optional codec-aware link-power integration.
- Important symbols: `sof_hda_bus_init()` and `sof_hda_bus_exit()`; when codec support is enabled, private helpers `update_codec_wake_enable()`, `sof_hda_bus_link_power()`, and `bus_core_ops`.
- Dependencies: conditional on `CONFIG_SND_SOC_SOF_HDA_LINK` and `..._HDA_AUDIO_CODEC`; uses ALSA HD-audio ext bus helpers and optional codec extension ops from `hdac_hda`.
- Integration role: sets up the `hdac_bus` embedded in the SOF device so later controller, codec, and stream code can use a consistent bus instance whether or not real HDA link support is compiled in.
- Risks/study notes: wake-enable handling is coupled to link power state and i915 display-power references; the non-HDA-link fallback manually zeroes and initializes only a minimal bus subset.
