# Research: sources/bpf-next/sound/soc/ti/omap-hdmi.c

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/ti/omap-hdmi.c`
ASoC wrapper around OMAP DSS HDMI audio ops, exposing a playback-only CPU DAI plus a dummy-codec card. `struct hdmi_audio_data` ties DMA info, DSS audio descriptors, IEC60958 channel status, CEA-861 audio infoframe state, and a single tracked `current_stream`; `hw_params` fills IEC/CEA fields from ALSA params and configures DSS, while `startup` installs period/buffer alignment constraints and hands DMA data to the DAI. Dependencies are platform data `struct omap_hdmi_audio_pdata`, `struct omap_hdmi_audio_ops`, `struct omap_dss_audio`, DMAengine PCM, and `sdma-pcm`. Risks: only one active stream is supported and enforced informally through `current_stream`; omap5 DAI advertises only `S16_LE` while omap4 also permits `S24_LE`; the code hardcodes channel allocations for 2/6/8 channels only. Study notes: the driver registers the component on `ad->dssdev` but the card on the platform device, so ownership spans two devices.
