# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi5_core.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi5_core.c`
- Purpose: OMAP5 HDMI core implementation for DDC/I2C EDID access, frame-composer/video-path programming, CSC/range setup, AVI/audio infoframes, and audio packet/core configuration.
- Important symbols: `hdmi5_read_edid()`, `hdmi5_configure()`, `hdmi5_audio_config()`, `hdmi_core_ddc_init()/edid()/uninit()`, `hdmi_core_write_avi_infoframe()`, `hdmi5_core_audio_config()`.
- Dependencies: `drm_edid.h` for `EDID_LENGTH`, ALSA IEC/CEA definitions, shared HDMI helpers/macros, and WP-side format/DMA programming.
- Integration role: programs the larger HDMI5 core after PLL/PHY/WP are prepared by `hdmi5.c`; owns frame composer, packetizer, CSC, sampler, and audio frame composer state.
- Risks: EDID read returns `len` on success even if only base block or truncated extensions were read; polling-based I2C with fixed retry/sleep budget; only limited range and 24-bit color are supported; audio path rejects non-16-bit samples.
- Study notes: AVI programming unpacks the packed infoframe and writes decomposed FC fields, unlike HDMI4 which writes raw bytes into packet RAM; audio layout handling distinguishes only 2/6/8-channel modes.
