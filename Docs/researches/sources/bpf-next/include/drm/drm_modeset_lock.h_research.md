# Research: sources/bpf-next/include/drm/drm_modeset_lock.h

Source group: `group-003718-f390a911594f`
Grouped report: `Docs/researches/groups/group-003718-f390a911594f_research.md`

## `sources/bpf-next/include/drm/drm_modeset_lock.h`
- Purpose: DRM’s wound-wait modeset locking API for atomic KMS object locking and deadlock backoff.
- Important symbols: `struct drm_modeset_acquire_ctx`, `struct drm_modeset_lock`, `drm_modeset_acquire_init/fini`, `drm_modeset_lock/unlock`, `drm_modeset_backoff`, `drm_modeset_lock_all_ctx`, and the `DRM_MODESET_LOCK_ALL_BEGIN/END` macros.
- Dependencies/integration: built on `ww_mutex`; integrates directly with `drm_mode_config.connection_mutex` and per-object modeset locks.
- Integration role: provides the canonical locking protocol for multi-object atomic updates. The acquire context tracks held locks and the contended lock across retries.
- Risks/study notes: callers must honor `-EDEADLK` by backing off through `drm_modeset_backoff()`. The begin/end macros encode this retry loop and also special-case non-atomic drivers by taking `mode_config.mutex`. Misusing trylock mode is explicitly restricted to panic contexts.
