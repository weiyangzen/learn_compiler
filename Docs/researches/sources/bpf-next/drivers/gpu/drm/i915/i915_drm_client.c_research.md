# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_drm_client.c

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_drm_client.c`
Purpose and integration: per-open-client accounting object for fdinfo and internal object/context tracking. It allocates/frees `struct i915_drm_client`, tracks context membership, and under `CONFIG_PROC_FS` collects object memory/runtime statistics surfaced through `i915_drm_client_fdinfo()`.

Important symbols/config: `obj_meminfo()` aggregates private/shared/resident/active/purgeable bytes per memory region; `show_meminfo()` walks both public GEM handles and client-owned internal objects via RCU; `show_client_class()` sums engine runtime by uABI engine class using `past_runtime[]` plus live contexts; object tracking uses `i915_drm_client_add_object()`, `remove_object()`, and `add_context_objects()`.

Risks and study notes: concurrency is central. Public objects are protected by `file->table_lock`; internal object lists use `objects_lock` plus RCU and `i915_gem_object_get_rcu()`. Accounting depends on object region IDs and reservation fence state, so it is observational rather than authoritative scheduling state. This file is mostly instrumentation, not core execution logic.
