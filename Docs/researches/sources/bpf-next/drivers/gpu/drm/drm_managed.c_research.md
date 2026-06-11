# Research: sources/bpf-next/drivers/gpu/drm/drm_managed.c

Source group: `group-001633-68509cc446c3`
Grouped report: `Docs/researches/groups/group-001633-68509cc446c3_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_managed.c`
- **Purpose:** DRM-managed resource subsystem (`drmm_*`) tied to `struct drm_device` lifetime rather than the underlying physical device lifetime.
- **Important symbols:** Internal resource wrappers `struct drmres_node`/`struct drmres`, allocator `alloc_dr()`, list operations `add_dr()/del_dr()`, teardown `drm_managed_release()`, action APIs `__drmm_add_action()`, `__drmm_add_action_or_reset()`, `drmm_release_action()`, memory APIs `drmm_kmalloc()`, `drmm_kstrdup()`, `drmm_kfree()`, and canned release helpers `__drmm_mutex_release()` / `__drmm_workqueue_release()`.
- **Dependencies/configuration:** Uses `dev->managed.resources` plus `dev->managed.lock`, `kmalloc_node_track_caller()`, `kstrdup_const()`, and DRM debug logging. `drmm_add_final_kfree()` records a final container free pointer with sanity checks on object layout.
- **Integration role:** Lets DRM drivers register cleanup actions and allocations during probe/init and have them unwound automatically at final `drm_dev_put()`, even if the DRM device outlives the backing hardware object.
- **Risks:** Correctness depends on pairing only managed allocations/actions with the matching release helpers; `drmm_kfree()`/`drmm_release_action()` warn if the target is not found. Concurrency is supported via the managed-list spinlock, but release callbacks run after list removal and outside the lock, so driver callbacks must be independently safe.
- **Study notes:** Resources are inserted at the list head with `list_add()`, and `drm_managed_release()` walks from head to tail, so cleanup order is LIFO as documented. `drmm_release_action()` searches in reverse order, matching the most recently added compatible action first.
