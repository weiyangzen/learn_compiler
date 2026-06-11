# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi5_core.c

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi5_core.c`
Implements OMAP5 HDMI core programming: DDC/I2C master setup and EDID reads, video path programming, AVI infoframe emission, quantization-range CSC setup, and audio core/audio-infoframe configuration. Key symbols are `hdmi5_core_ddc_*`, `hdmi5_configure()`, `hdmi5_audio_config()`, and helpers like `hdmi_core_video_config()`, `hdmi_core_write_avi_infoframe()`, and `hdmi_core_configure_range()`. Depends on `hdmi5_core.h`, DRM EDID/infoframe helpers, ALSA IEC958/CEA structs, and wrapper helpers for timing/format/DMA setup; it is the low-level HDMI core register programming backend used by `hdmi5.c`. Risks/study note: EDID reads are polling-based with fixed retry timing, audio only accepts 16-bit LPCM, and quantization/deep-color behavior is simplified rather than fully negotiated.
