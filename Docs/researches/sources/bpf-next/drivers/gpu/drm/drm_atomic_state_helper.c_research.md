# Research: sources/bpf-next/drivers/gpu/drm/drm_atomic_state_helper.c

Source group: `group-001626-c2b56f86c436`
Grouped report: `Docs/researches/groups/group-001626-c2b56f86c436_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_atomic_state_helper.c`
- Purpose: default reset/duplicate/destroy helpers for DRM atomic state objects, covering CRTC, plane, connector, private-object, and bridge state allocation/lifecycle.
- Important symbols: `__drm_atomic_helper_*_reset`, `drm_atomic_helper_*_reset`, `__drm_atomic_helper_*_duplicate_state`, `drm_atomic_helper_*_duplicate_state`, `__drm_atomic_helper_*_destroy_state`, `drm_atomic_helper_*_destroy_state`, plus TV-specific connector helpers and bridge/private-object helpers.
- State initialization details: CRTC reset sets `crtc` and default `background_color`; plane reset sets defaults for `rotation`, alpha, blend mode, optional color encoding/range, color pipeline bypass, zpos, cursor hotspot; connector reset just binds `connector`; bridge/private-object reset binds the embedded `obj`.
- Duplicate/destroy behavior: duplicates retain referenced blobs/framebuffers/connectors via refcounting, but clear transient commit/fence/job/event state; destroy paths release blobs, FB refs, fences, writeback jobs, commits, and connector references. CRTC duplication explicitly clears derived flags (`mode_changed`, `connectors_changed`, etc.) and cancels self-refresh.
- Dependencies/integration: relies on DRM property defaults, framebuffer/property blob refcount APIs, writeback cleanup, dma-fence, vblank reset, and bridge state being implemented as a `drm_private_obj` state.
- Risks/study notes: transient fields are deliberately scrubbed on duplicate, so persisted/resumed state is not a byte-for-byte replay object; CRTC destroy has special handling for aborted nonblocking commits via `abort_completion`; plane reset/destroy split ownership between helper and caller (`__...destroy_state` vs outer `kfree`). This file is the lifecycle counterpart to `drm_atomic_helper_swap_state()` and suspend/resume paths in `drm_atomic_helper.c`.
