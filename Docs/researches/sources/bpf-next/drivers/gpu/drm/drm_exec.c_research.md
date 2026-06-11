# Research: sources/bpf-next/drivers/gpu/drm/drm_exec.c

Source group: `group-001630-66ad2e432f96`
Grouped report: `Docs/researches/groups/group-001630-66ad2e432f96_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_exec.c`
- Purpose: lock orchestration helper for multi-object GEM operations. It wraps the wound/wait retry loop needed to lock several `dma_resv`-backed GEM objects safely and optionally reserve fence slots on each.
- Important symbols/configuration: `struct drm_exec` tracks flags, locked-object array, contention state, prelocked object, and WW acquire context; `DRM_EXEC_DUMMY` marks first entry into the retry loop; `drm_exec_init()` sizes the tracking array; `drm_exec_cleanup()` drives the retry protocol; `drm_exec_lock_obj()`, `drm_exec_prepare_obj()`, and `drm_exec_prepare_array()` are the main entry points; `drm_exec_unlock_obj()` removes one object from the lock set.
- Dependencies: `drm_gem_object`, `dma_resv` locking/reservation APIs, WW mutex semantics, and vmalloc-backed dynamic arrays (`kvmalloc_array`, `kvrealloc`, `kvfree`).
- Integration role: this is a generic DRM execution-context primitive for command submission, VM updates, and other operations that must lock multiple GEM reservations in a deadlock-safe order. Callers iterate until `drm_exec_cleanup()` reports all locks acquired, then add fences or perform hardware prep.
- Locking model: on `-EDEADLK`, the contended object is retained, all prior locks are later dropped, and the next retry locks the contended object first via `drm_exec_lock_contended()`. The helper also tracks object references so cleanup can unlock and put everything deterministically.
- Risks: callers must respect the retry-loop contract or they can leak refs/locks; `drm_exec_unlock_obj()` is optimized for recently locked objects and becomes less efficient for older entries; allocation failures during object tracking can surface mid-locking; duplicate-object handling depends on `DRM_EXEC_IGNORE_DUPLICATES`.
- Study notes: the key logic is in the interplay between `drm_exec_lock_obj()`, `drm_exec_cleanup()`, and `drm_exec_unlock_all()`. The documentation block at the top is a faithful guide to intended usage.
