# Research: sources/bpf-next/sound/hda/codecs/hdmi/simplehdmi.c

Source group: `group-004221-cf0030041862`
Grouped report: `Docs/researches/groups/group-004221-cf0030041862_research.md`

## `sources/bpf-next/sound/hda/codecs/hdmi/simplehdmi.c`
Purpose: minimal HDMI helper layer for codecs with a single converter/pin and little or no dynamic HDMI discovery logic. It provides a stripped-down probe/build/init/open path reused by VIA and old Nvidia MCP code.

Important symbols/configuration:
- Core helpers: `snd_hda_hdmi_simple_probe()`, `snd_hda_hdmi_simple_build_pcms()`, `snd_hda_hdmi_simple_build_controls()`, `snd_hda_hdmi_simple_init()`, `snd_hda_hdmi_simple_pcm_open()`.
- `simple_pcm_playback` defines the default 2-channel playback ops.
- Uses `spec->multiout` for digital open/prepare/close.
- Simple jack support via `simple_hdmi_build_jack()` and `snd_hda_hdmi_simple_unsol_event()`.

Dependencies/integration:
- Consumes the shared `hdmi_spec`/`hdmi_spec_per_*` types from `hdmi_local.h`, but does not use the large generic HDMI parser/state machine.
- Exported under `SND_HDA_CODEC_HDMI` for vendor drivers like `nvhdmi-mcp.c`.

Risks:
- The remove path frees `spec` directly and does not mirror the richer teardown in generic HDMI; it is only safe for the simple allocation pattern here.
- Assumes exactly one pin and one converter in probe.
- Channel constraints are coarse: either a provided list or step-of-2.

Study notes:
- This file is the cleanest entry point for understanding the older “single-path” HDMI codec model.
- `snd_hda_hdmi_simple_probe()` shows the smallest viable `hdmi_spec` setup.
