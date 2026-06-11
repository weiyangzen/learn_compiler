# Research: sources/bpf-next/include/sound/hdmi-codec.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/hdmi-codec.h`
- Public ASoC-facing API for generic HDMI codec/encoder drivers.
- Important symbols: `hdmi_codec_daifmt`, `hdmi_codec_params`, callback table `hdmi_codec_ops`, platform data `hdmi_codec_pdata`, and `HDMI_CODEC_DRV_NAME`.
- Dependencies: OF graph, Linux HDMI infoframes, ASoC core, IEC958 definitions.
- Integration role: standard contract between CPU DAI side and HDMI encoder components for startup, parameter programming, mute, ELD, DAI discovery, and plug callbacks.
- Risks/study notes: either `prepare` or `hw_params` is mandatory by comment, but not enforced in type system; board data flags (`i2s`, `spdif`, no-capture/playback variants) materially shape exposed capabilities.
