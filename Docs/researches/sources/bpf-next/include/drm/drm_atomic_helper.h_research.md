# Research: sources/bpf-next/include/drm/drm_atomic_helper.h

Source group: `group-003716-667ffd2f65d2`
Grouped report: `Docs/researches/groups/group-003716-667ffd2f65d2_research.md`

## `sources/bpf-next/include/drm/drm_atomic_helper.h`
- Purpose: public helper API for implementing atomic checks, atomic commits, legacy emulation on top of atomic, plane preparation/cleanup, and bridge/CRTC sequencing.
- Important symbols: `DRM_PLANE_NO_SCALING`; end-to-end helpers such as `drm_atomic_helper_check()`, `drm_atomic_helper_commit()`, `drm_atomic_helper_swap_state()`, `drm_atomic_helper_setup_commit()`, `drm_atomic_helper_commit_hw_done()`, and `drm_atomic_helper_commit_cleanup_done()`; iteration macros over planes attached to a CRTC state; state transition predicates `drm_atomic_plane_enabling()` / `drm_atomic_plane_disabling()`.
- Dependencies: includes `drm_modeset_helper_vtables.h`, `drm_modeset_helper.h`, `drm_atomic_state_helper.h`, and transitively depends on the atomic core types from `drm_atomic.h` and object definitions from `drm_crtc.h`.
- Integration role: sits between DRM core and drivers. Drivers wire these helpers into mode_config/plane/connector/CRTC callbacks instead of hand-rolling commit sequencing, legacy IOCTL translation, suspend/resume state duplication, and bridge/encoder ordering.
- Risks: helpers assume drivers obey atomic semantics and callback contracts. Deprecated non-atomic bridge hooks are still present; mixing them with atomic hooks incorrectly can create double-programming or ordering bugs. `drm_atomic_helper_wait_for_fences()` / vblank / flip helpers imply asynchronous sequencing that drivers must honor with correct completion signaling.
- Study notes: the helper surface maps closely to the atomic commit pipeline: check, prepare, swap, modeset disable, plane commit, enable, fence/vblank completion, cleanup. The CRTC-plane iteration macros explicitly use `__drm_atomic_get_current_plane_state()`, so lock safety concerns from `drm_atomic.h` carry through here.
