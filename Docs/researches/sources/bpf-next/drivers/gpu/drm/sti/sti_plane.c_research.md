# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_plane.c

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_plane.c`
Common plane utilities. `sti_plane_to_str()` gives stable labels used across logs/debugfs. `sti_plane_update_fps()` accumulates frame/field counters over a 3-second window and populates printable stats; if `fps_info.output` is set via debugfs, it logs them to dmesg. `sti_plane_init_property()` attaches zpos properties: mutable `0..6` for primary/overlay, immutable `7` for cursor. Dependencies: DRM plane state/fb data and `ktime`. Risks: FPS reporting uses live plane state and only updates on new-frame calls, so field-only activity is partial.
