# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi4_core.c

Source group: `group-001756-cfb12d76b6bf`
Grouped report: `Docs/researches/groups/group-001756-cfb12d76b6bf_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi4_core.c`
- Purpose: HDMI core programming library for OMAP4-class hardware. Covers DDC/EDID reads, core reset and video configuration, infoframe programming, audio configuration/start/stop, register dumping, and SoC feature discovery.
- Important symbols: `hdmi4_core_ddc_init`, `hdmi4_core_ddc_read`, `hdmi4_core_powerdown_disable`, `hdmi4_configure`, `hdmi4_audio_config`, `hdmi4_audio_start`/`stop`, `hdmi4_core_dump`, `hdmi4_core_init`.
- Dependencies: low-level HDMI register definitions/macros from `hdmi.h`/`hdmi4_core.h`, ALSA IEC958/CEA audio metadata, and SoC matching.
- Integration role: called by `hdmi4.c` to perform the actual core-side programming once wrapper/PLL/PHY/power are ready. It also provides the DDC backend used by bridge EDID reading.
- Configuration surface: `hdmi4_features` chosen via `soc_device_match()` control whether CTS is software-driven and whether audio uses MCLK; audio behavior is derived from IEC60958 and CEA infoframe fields supplied by upper layers.
- Risks: DDC is synchronous and polling-heavy; audio setup mutates the caller-provided CEA infoframe channel count in-place for >2-channel cases; multiple magic register values are encoded directly from hardware expectations.
- Study notes: read `hdmi4_configure()` for video path and `hdmi4_audio_config()` for audio path. This file is the best place to see how abstract mode/audio data is translated into hardware register programming.
