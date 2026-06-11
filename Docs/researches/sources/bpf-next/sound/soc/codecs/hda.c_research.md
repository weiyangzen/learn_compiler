# Research: sources/bpf-next/sound/soc/codecs/hda.c

Source group: `group-004287-b0d06e0e1245`
Grouped report: `Docs/researches/groups/group-004287-b0d06e0e1245_research.md`

## `sources/bpf-next/sound/soc/codecs/hda.c`
- Dynamic HDA-to-ASoC bridge for modern HD-audio codecs. It creates one ASoC DAI per parsed HDA PCM, registers DAPM widgets/routes for non-display codecs, and manages the HDA codec lifecycle on attach/detach.
- `hda_codec_create_dais()` derives ASoC stream caps from each `struct hda_pcm`; `hda_codec_probe()` powers the link, creates the HDA codec device, initializes regmap, runs the legacy codec probe, parses PCMs, registers DAIs, and completes control registration for non-display codecs.
- Integration exports `soc_hda_ext_bus_ops` so an HD-audio extended bus can hand codec devices to ASoC. Display codecs are special-cased because they depend on i915/display power integration.
- Risks/study notes: probe/remove error handling is intricate because PM, link refs, display power, codec registration, and DAI registration must unwind in order; DAPM widgets are fixed to three AIF/pin pairs and are not topology-derived.
