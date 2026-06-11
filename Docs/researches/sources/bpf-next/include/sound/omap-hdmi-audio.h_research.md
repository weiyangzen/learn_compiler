# Research: sources/bpf-next/include/sound/omap-hdmi-audio.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/omap-hdmi-audio.h`
- OMAP-specific HDMI audio support interface.
- Important symbols: `omap_dss_audio`, `omap_hdmi_audio_ops`, and `omap_hdmi_audio_pdata`.
- Dependencies: OMAP DSS platform data, IEC958/CEA audio structures.
- Integration role: ties ALSA/ASoC HDMI audio logic to OMAP display subsystem callbacks and DMA address exposure.
- Risks/study notes: callback contract includes abort/start/stop/config paths; platform data must remain synchronized with display driver versioning.
