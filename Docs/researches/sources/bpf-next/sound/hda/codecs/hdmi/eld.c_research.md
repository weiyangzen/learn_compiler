# Research: sources/bpf-next/sound/hda/codecs/hdmi/eld.c

Source group: `group-004220-05e9ef0dce93`
Grouped report: `Docs/researches/groups/group-004220-05e9ef0dce93_research.md`

## `sources/bpf-next/sound/hda/codecs/hdmi/eld.c`
- Purpose: shared ELD (EDID-Like Data) fetch, decode-support, procfs inspection, and PCM-capability derivation for HDMI codecs.
- Important symbols:
  `snd_hdmi_get_eld_size()` and `snd_hdmi_get_eld()` read the hardware ELD buffer through standard HDMI verbs.
  `snd_hdmi_print_eld_info()` / `snd_hdmi_write_eld_info()` provide procfs debug/edit hooks when `CONFIG_SND_PROC_FS` is enabled.
  `snd_hdmi_eld_update_pcm_info()` reduces PCM stream capabilities to what the monitor advertises in parsed ELD SADs.
- Dependencies: ALSA HDA core verb access, parsed HDMI ELD structures (`struct snd_parsed_hdmi_eld`, `struct snd_cea_sad`), and HDA channel-map support headers.
- Integration role: reusable utility layer for HDMI codec drivers. Generic/vendor drivers fetch ELD here, then use the parsed sink capabilities to constrain exposed playback formats/rates/channel counts.
- Risks:
  `snd_hdmi_get_eld()` explicitly races with graphics-driver ELD updates and returns `-EINVAL` on transient invalid bytes;
  it contains hardware-specific workarounds like forcing size `128` if zero;
  procfs write support can mutate parsed ELD state for debugging, so behavior may diverge from hardware truth in debug scenarios.
- Study notes: the critical runtime path is `snd_hdmi_get_eld()` plus `snd_hdmi_eld_update_pcm_info()`: first fetch/validate sink data, then intersect sink-advertised capabilities with codec-advertised capabilities.
