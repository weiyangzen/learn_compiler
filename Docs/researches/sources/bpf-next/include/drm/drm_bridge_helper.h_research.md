# Research: sources/bpf-next/include/drm/drm_bridge_helper.h

Source group: `group-003716-667ffd2f65d2`
Grouped report: `Docs/researches/groups/group-003716-667ffd2f65d2_research.md`

## `sources/bpf-next/include/drm/drm_bridge_helper.h`
- Purpose: tiny helper surface for bridge-related CRTC reset.
- Important symbols: `drm_bridge_helper_reset_crtc(struct drm_bridge *bridge, struct drm_modeset_acquire_ctx *ctx)`.
- Dependencies: forward declarations only.
- Integration role: bridges that need to trigger CRTC-side reset/recovery can use this helper instead of duplicating acquire-context logic.
- Risks: acquire-context-based helpers usually participate in modeset locking and deadlock retry flows; misuse likely causes lock ordering problems.
- Study notes: sparse header; the existence of this helper suggests bridge code sometimes needs to reach “upstream” into encoder/CRTC state management.
