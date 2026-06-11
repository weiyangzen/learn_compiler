# Research: sources/bpf-next/include/drm/drm_eld.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_eld.h`
Defines ELD (EDID-Like Data) layout constants and helpers for audio capability transport, mainly for HDMI/DP audio sinks. Important helpers are `drm_eld_mnl()`, `drm_eld_sad()`, `drm_eld_sad_count()`, `drm_eld_calc_baseline_block_size()`, `drm_eld_size()`, and getters for speaker allocation and connection type, plus SAD get/set functions. It depends only on basic types and `cea_sad`, fitting as a compact audio-capability parsing layer above EDID-derived data. Risks are bounds/format validation: helpers explicitly reject unexpected ELD versions or monitor-name lengths.
