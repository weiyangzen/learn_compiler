# Research: sources/bpf-next/include/sound/pcm_drm_eld.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/pcm_drm_eld.h`
- Helpers and data model for parsed HDMI ELD/CEA audio capability handling.
- Important symbols: ELD and audio coding enums, `snd_cea_sad`, `snd_parsed_hdmi_eld`, `snd_parse_eld`, `snd_pcm_hw_constraint_eld`, and proc-print helper.
- Dependencies: device core, PCM runtime, optional procfs.
- Integration role: constrains PCM capabilities to sink-advertised HDMI/DP audio support and exposes parsed diagnostics.
- Risks/study notes: ELD parsing is format-sensitive and bounded by small fixed maxima (`ELD_MAX_SAD`, `ELD_MAX_MNL`); sink misreports are likely an implementation concern.
