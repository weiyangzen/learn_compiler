# Research: sources/bpf-next/include/uapi/drm/drm_sarea.h

Source group: `group-003862-cf87ed4f95d5`
Grouped report: `Docs/researches/groups/group-003862-cf87ed4f95d5_research.md`

## `sources/bpf-next/include/uapi/drm/drm_sarea.h`

- Purpose: legacy SAREA shared-memory ABI definitions used by older DRM drivers/userspace for shared lock/frame/drawable state.
- Important symbols: architecture-dependent `SAREA_MAX`, `SAREA_MAX_DRAWABLES`, `SAREA_DRAWABLE_CLAIMED_ENTRY`, and structs `drm_sarea_drawable`, `drm_sarea_frame`, `drm_sarea`.
- Dependencies/integration: includes `drm.h`; `drm_sarea` embeds `drm_hw_lock` twice plus drawable table, frame info, and a `drm_context_t`.
- Integration role: models a page-sized-or-larger shared area with locking and drawable bookkeeping, exposed to userspace in old DRI-style flows.
- Risks: explicitly legacy-looking API surface, fixed-size tables, architecture-specific size ceilings, and shared lock state make it fragile and unsuitable for modern extensibility.
- Study notes: useful mainly for historical DRM ABI understanding. The file is small and centered on one composite shared-memory struct.
