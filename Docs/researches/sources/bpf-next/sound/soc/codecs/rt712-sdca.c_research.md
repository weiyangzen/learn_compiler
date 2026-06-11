# Research: sources/bpf-next/sound/soc/codecs/rt712-sdca.c

Source group: `group-004317-c8dc029309a5`
Grouped report: `Docs/researches/groups/group-004317-c8dc029309a5_research.md`

## `sources/bpf-next/sound/soc/codecs/rt712-sdca.c`
Main RT712 SDCA codec implementation: it combines jack codec, optional speaker amp, and optional DMIC component registration in one private object, then handles calibration, HID/button parsing, DAPM graphs, ALSA controls, stream setup for AIF1/AIF2/AIF3, and VA/VB hardware-specific IO init. Important symbols are the variant branches `rt712_sdca_va_io_init()`/`rt712_sdca_vb_io_init()`, jack workers, per-function mute/gain helpers, optional DMIC component driver registration via `sdca_device_quirk_match()`, and `rt712_sdca_pcm_hw_params()` mapping AIF1 to DP1/DP4, AIF2 to DP3, and AIF3 to DP8. Key risks are substantial variant-dependent behavior, dependence on ACPI quirks for DMIC exposure, a “log and continue” path when VA hardware exposes SMART_MIC or VB lacks it, duplicated multi-channel DMIC control logic, and many unchecked `regmap_write()` calls in critical init/calibration sequences.
