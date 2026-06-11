# Research: sources/bpf-next/include/drm/drm_managed.h

Source group: `group-003718-f390a911594f`
Grouped report: `Docs/researches/groups/group-003718-f390a911594f_research.md`

## `sources/bpf-next/include/drm/drm_managed.h`
- Purpose: DRM-managed resource API, analogous to devres but tied to `struct drm_device` lifetime. It provides cleanup actions, managed allocations, and managed mutex/workqueue helpers.
- Important symbols: `drmm_add_action`, `drmm_add_action_or_reset`, `drmm_release_action`, `drmm_kmalloc/kzalloc/kmalloc_array/kcalloc/kstrdup/kfree`, `drmm_mutex_init`, and `drmm_alloc_ordered_workqueue`.
- Dependencies/configuration: uses GFP allocation flags, overflow checking, mutexes, workqueues, and DRM device final `drm_dev_put()` cleanup ordering. Cleanup functions are passed as `drmres_release_t`.
- Integration role: simplifies driver teardown by tying resource release to DRM device lifetime rather than probe/remove spaghetti.
- Risks/study notes: the API is intentionally LIFO for cleanup actions. `drmm_add_action_or_reset()` changes failure semantics by running cleanup immediately on registration failure, so callers must ensure idempotent release logic. The array helpers explicitly guard multiplication overflow.
