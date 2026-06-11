# Research: sources/bpf-next/sound/soc/sdw_utils/soc_sdw_rt711.c

Source group: `group-004384-f0f1c0567b0b`
Grouped report: `Docs/researches/groups/group-004384-f0f1c0567b0b_research.md`

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_rt711.c`
This file adds RT711-specific jack routing plus pre-probe SoundWire software-node injection for `realtek,jd-src`. `rt711_add_codec_device_props()` must run before card registration, `asoc_sdw_rt711_init()` finds the slave device by name and stores a referenced `headset_codec_dev`, `asoc_sdw_rt711_exit()` removes the software node and drops the reference, and `asoc_sdw_rt711_rtd_init()` handles routes/jack/buttons similarly to RT5682/RT700. Dependencies include SoundWire bus enumeration and `ctx->mc_quirk`; study note: this file’s init/exit pairing is the older non-SDCA Realtek jack-property path.
