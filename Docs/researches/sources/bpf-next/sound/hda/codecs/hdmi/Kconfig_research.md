# Research: sources/bpf-next/sound/hda/codecs/hdmi/Kconfig

Source group: `group-004220-05e9ef0dce93`
Grouped report: `Docs/researches/groups/group-004220-05e9ef0dce93_research.md`

## `sources/bpf-next/sound/hda/codecs/hdmi/Kconfig`
- Purpose: Kconfig entrypoint for HDMI/DisplayPort HDA codec drivers.
- Important configuration:
  `SND_HDA_CODEC_HDMI` is the umbrella tristate.
  Subdrivers are split into `GENERIC`, `SIMPLE`, `INTEL`, `ATI`, `NVIDIA`, `NVIDIA_MCP`, and `TEGRA`.
  `SND_HDA_INTEL_HDMI_SILENT_STREAM` enables always-on silent stream/KAE for Intel HDMI.
- Dependencies/selection:
  `SND_HDA_CODEC_HDMI_GENERIC` selects `SND_DYNAMIC_MINORS` and `SND_PCM_ELD`, with the explicit note that dynamic minors are mandatory for DP MST multi-stream handling.
  Vendor configs default to `y` and mostly select either the generic or simple HDMI support layer.
- Integration role: determines which codec driver objects from `hdmi/Makefile` get built and documents the feature split between shared generic/simple layers and vendor glue drivers.
- Risks:
  defaults are broad, so most builds include many HDMI codec drivers unless `EXPERT` is used;
  enabling Intel silent stream trades latency behavior against power/resource retention.
- Study notes: useful for understanding intended layering: Intel/ATI/Nvidia/Tegra are thin vendor adapters on top of `hdmi.c` or `simplehdmi.c`.
