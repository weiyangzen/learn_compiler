# Research: sources/bpf-next/drivers/gpu/drm/drm_modeset_lock.c

Source group: `group-001634-21f1fe5a6014`
Grouped report: `Docs/researches/groups/group-001634-21f1fe5a6014_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_modeset_lock.c`
Purpose: DRM KMS locking infrastructure built on `ww_mutex`, providing acquire contexts, deadlock backoff, all-lock helpers, and debugging support for modeset object locking.

Important symbols/configuration:
- Global ww class: `crtc_ww_class`.
- Debug stack capture under `CONFIG_DRM_DEBUG_MODESET_LOCK` with stack depot.
- Acquire-context lifecycle: `drm_modeset_acquire_init()`, `drm_modeset_acquire_fini()`, `drm_modeset_drop_locks()`, `drm_modeset_backoff()`.
- Lock lifecycle: `drm_modeset_lock_init()`, `drm_modeset_lock()`, `drm_modeset_lock_single_interruptible()`, `drm_modeset_unlock()`.
- Broad helpers: deprecated `drm_modeset_lock_all()/unlock_all()` and preferred `drm_modeset_lock_all_ctx()`.
- Debug assertion: `drm_warn_on_modeset_not_all_locked()`.

Dependencies:
- Linux ww_mutex and stack depot.
- DRM device/CRTC/plane/private object iteration.
- Atomic and KMS debug infrastructure.

Integration role:
- Foundation for safe multi-object KMS locking, especially atomic userspace paths where lock order is not fixed.
- Used pervasively by ioctl/property/state code that must take multiple modeset locks without deadlock.

Risks:
- Callers must honor the ww-mutex protocol: on `-EDEADLK`, stop taking new locks, call `drm_modeset_backoff()`, and retry.
- Deprecated global-context helpers stash state in `dev->mode_config.acquire_ctx`; nesting or misuse is brittle.
- `drm_modeset_drop_locks()` warns if a contended lock exists but backoff was skipped, which indicates broken protocol.
- `trylock_only` mode assumes caller already holds/acquires the ww acquire context correctly.

Study notes:
- The file’s central abstraction is that a `drm_modeset_acquire_ctx` owns the list of locks currently held, enabling uniform unwind.
- `drm_modeset_lock_all_ctx()` takes connection mutex, then all CRTCs, planes, and private objects; it intentionally does not take `mode_config.mutex`.
- The documentation block at top is worth studying; it describes the expected retry loop precisely.
