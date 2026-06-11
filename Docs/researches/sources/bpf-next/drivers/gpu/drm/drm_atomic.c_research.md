# Research: sources/bpf-next/drivers/gpu/drm/drm_atomic.c

Source group: `group-001625-9c4565ad80ce`
Grouped report: `Docs/researches/groups/group-001625-9c4565ad80ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_atomic.c`
- Purpose: core DRM atomic state implementation: allocation/lifetime, per-object state acquisition with locking, core validity checks, commit entry points, helper conversion from legacy set_config, private-object support, and debug state dumping.
- Important symbols: state lifecycle (`drm_atomic_state_init()`, `drm_atomic_state_alloc()`, `drm_atomic_state_clear()`, `__drm_atomic_state_free()`), acquisition (`drm_atomic_get_crtc_state()`, `_plane_state()`, `_connector_state()`, `_colorop_state()`, `_private_obj_state()`, `_bridge_state()`), validation (`drm_atomic_check_only()`), commit (`drm_atomic_commit()`, `drm_atomic_nonblocking_commit()`), and dependency expansion (`drm_atomic_add_affected_connectors()`, `_planes()`, `_colorops()`, `drm_atomic_add_encoder_bridges()`).
- Dependencies/integration: tightly coupled to `mode_config` object counts, modeset locks, object `atomic_duplicate_state` / `atomic_destroy_state` hooks, writeback, bridge/private-object infrastructure, and driver `mode_config.funcs->atomic_check/atomic_commit`.
- Core checks: planes require `(crtc && fb) || (!crtc && !fb)`, legal CRTC/format/mode geometry, valid damage clips, and no direct active CRTC switching; CRTCs enforce active=>enabled, mode_blob consistency, and no events on pipes that stay off; connectors clamp `max_bpc` and validate writeback jobs.
- Concurrency/lifetime: every `drm_atomic_get_*_state()` locks the relevant object and duplicates current state into the transaction. `-EDEADLK` remains a first-class restart signal everywhere. `state->checked` prevents mutating a state after validation. Device references are held because async commits can outlive the ioctl.
- Private object model: `drm_atomic_private_obj_init()` and friends let drivers track shared hardware state with the same duplicate/check/commit pattern as public DRM objects; bridges are layered on top of this with `drm_atomic_get_bridge_state()`.
- Risks: callers must restart whole transactions on ww-mutex deadlocks; `allow_modeset` gates whether checkers may introduce full modesets; connector-state array growth is dynamic and depends on connector index stability. Debug dumps inspect “new” state and are only safe before commit HW-done.
- Study notes: `drm_atomic_check_only()` is the central sequencing point: core object checks first, then driver `atomic_check()`, then `allow_modeset` enforcement and affected/requested CRTC accounting. `__drm_atomic_helper_set_config()` shows how legacy setcrtc requests are translated into atomic state for the primary plane + output routing.
