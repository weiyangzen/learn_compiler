# Research: sources/bpf-next/sound/soc/codecs/hdac_hda.c

Source group: `group-004287-b0d06e0e1245`
Grouped report: `Docs/researches/groups/group-004287-b0d06e0e1245_research.md`

## `sources/bpf-next/sound/soc/codecs/hdac_hda.c`
- Older ASoC extension layer for reusing legacy HDA codec drivers with fixed DAIs. It registers generic analog/digital/alt-analog DAIs, plus fixed HDMI DAIs when `need_display_power` is set.
- `hdac_hda_priv` caches per-DAI `stream_tag` and prepared HDA format values. DAI ops map ASoC DAIs to legacy `hda_pcm` entries, call stream open/close/prepare/cleanup, and use `snd_hdac_stream_format()` to build HDA stream words from ALSA params.
- Component probe creates the HDA codec device, optionally loads a patch firmware via module parameter `patch[]`, initializes regmap, runs the legacy codec probe, parses PCMs, and builds controls for non-HDMI codecs. Device probe registers either the generic or HDMI-specific component/DAI set.
- Risks/study notes: DAI-to-PCM matching is name-based (`"Analog"`, `"Digital"`, `"HDMI N"`) and therefore heuristic; advertised stub caps are broad and only later constrained by the codec; PM/link handling differs from `hda.c`, so the two bridges are similar in purpose but not interchangeable internally.
