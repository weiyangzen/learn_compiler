# Research: sources/bpf-next/include/drm/drm_atomic_uapi.h

Source group: `group-003716-667ffd2f65d2`
Grouped report: `Docs/researches/groups/group-003716-667ffd2f65d2_research.md`

## `sources/bpf-next/include/drm/drm_atomic_uapi.h`
- Purpose: narrow API layer for updating atomic state in response to userspace/KMS property changes.
- Important symbols: `drm_atomic_set_mode_for_crtc()`, `drm_atomic_set_mode_prop_for_crtc()`, `drm_atomic_set_crtc_for_plane()`, `drm_atomic_set_fb_for_plane()`, `drm_atomic_set_colorop_for_plane()`, and `drm_atomic_set_crtc_for_connector()`.
- Dependencies: forward-declared KMS types only; intended to be included widely without pulling the full atomic core definitions.
- Integration role: these helpers are the sanctioned mutators for core relationships inside atomic states. They encapsulate side effects such as connector/plane/CRTC linkage updates instead of having callers write structure fields directly.
- Risks: comment wording elsewhere in DRM makes clear that direct field assignment is often invalid. Misusing raw state fields instead of these helpers can desynchronize cross-object bookkeeping.
- Study notes: this header is small but important: it marks which state mutations are “publicly legal” during atomic assembly.
