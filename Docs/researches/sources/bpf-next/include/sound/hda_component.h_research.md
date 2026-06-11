# Research: sources/bpf-next/include/sound/hda_component.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/hda_component.h`
- Small compatibility layer between HD-audio and DRM audio-component infrastructure.
- Important symbols: `snd_hdac_set_codec_wakeup`, `snd_hdac_display_power`, `snd_hdac_sync_audio_rate`, `snd_hdac_acomp_get_eld`, init/exit/notifier helpers, plus `HDA_CODEC_IDX_CONTROLLER`.
- Dependencies: `drm/drm_audio_component.h` and core `hdac_bus` / `hdac_device`.
- Integration role: lets HDA codecs coordinate ELD, display power, and rate sync with display/GPU drivers.
- Risks/study notes: under `!CONFIG_SND_HDA_COMPONENT` most APIs degrade to no-op or `-ENODEV`; callers must tolerate absent display-side coordination.
