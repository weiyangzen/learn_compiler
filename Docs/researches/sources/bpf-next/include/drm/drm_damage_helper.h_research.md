# Research: sources/bpf-next/include/drm/drm_damage_helper.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_damage_helper.h`
Defines damage-tracking helpers for atomic plane updates, centered on `drm_atomic_helper_damage_iter` and iterator macro `drm_atomic_for_each_plane_damage`. Key functions initialize/advance damage iteration, validate plane damage, implement dirtyfb, and merge damage rectangles. It depends on `drm_atomic_helper.h`, `drm_plane_state`, `drm_rect`, framebuffer dirty IOCTL types, and therefore plugs into atomic plane update paths for partial refresh. Risk points are the “full update” fallback semantics and coordinate-space expectations (`rect` is clipped to plane source in framebuffer coordinates).
