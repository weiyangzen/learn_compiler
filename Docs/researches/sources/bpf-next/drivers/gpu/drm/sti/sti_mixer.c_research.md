# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_mixer.c

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_mixer.c`
Mixer register programming and debugfs. It owns background color module parameter `bkgcolor`, register access helpers, human-readable mixer/plane mappings, depth programming in crossbar register `GAM_MIXER_CRB`, and enable masks in `GAM_MIXER_CTL`. `sti_mixer_active_video_area()` programs active/background rectangles and enables the background; `sti_mixer_set_plane_depth()` maps plane descriptors to hardware depth IDs; `sti_mixer_set_plane_status()` toggles per-layer masks. Dependencies: VTG helpers for coordinate conversion and shared `sti_plane` descriptors. Risks: depth update rewrites both previous and target slots and assumes only one occurrence of a plane ID; cursor has fixed special handling and no depth programming.
