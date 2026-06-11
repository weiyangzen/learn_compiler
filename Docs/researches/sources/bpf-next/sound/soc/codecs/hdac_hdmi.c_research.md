# Research: sources/bpf-next/sound/soc/codecs/hdac_hdmi.c

Source group: `group-004287-b0d06e0e1245`
Grouped report: `Docs/researches/groups/group-004287-b0d06e0e1245_research.md`

## `sources/bpf-next/sound/soc/codecs/hdac_hdmi.c`
- Large Intel HDA-HDMI ASoC codec driver. It discovers HDMI converters and pins from HDA widgets, models MST-capable pins as multiple ports, parses ELD data from the DRM audio component, builds dynamic DAPM widgets/routes, exposes HDMI DAIs, and manages channel mapping, infoframes, and jack reporting.
- Important structures are `hdac_hdmi_cvt`, `hdac_hdmi_pin`, `hdac_hdmi_port`, `hdac_hdmi_pcm`, and `hdac_hdmi_priv`. Key flows include NID discovery (`hdac_hdmi_parse_and_map_nid()`), ELD/presence handling (`hdac_hdmi_present_sense*()`, notifier callback), dynamic DAPM construction (`create_fill_widget_route_map()`), and playback programming in DAPM events (`hdac_hdmi_setup_audio_infoframe()`, converter/pin power-up).
- Integration is deep: it uses HDA verbs and runtime PM, DRM ELD/audio-component hooks, ALSA HDMI channel-map helpers, device links to the card device, and extended HD-audio bus probing. Runtime PM explicitly toggles display power and codec link state.
- Risks/study notes: several mappings are hard-coded or platform-assumptive, such as vendor NIDs, `pin_nid = port + 0x04`, and `HDA_MAX_PORTS = 3`; state is split across DAPM, notifier work, and jack/ELD tracking, so race analysis matters; user mux selection can conflict with runtime connection-list changes managed by display firmware/driver.
