# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_drm_client.h

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_drm_client.h`
Purpose and integration: defines `struct i915_drm_client` and the small lifetime/accounting API used by file-private and context/object code. It bridges per-client runtime accounting into fdinfo and object ownership tracking.

Important symbols/config: `kref`, `ctx_lock`, `ctx_list`, optional `objects_lock`/`objects_list`, and `past_runtime[I915_LAST_UABI_ENGINE_CLASS + 1]`. Inline `i915_drm_client_get()/put()` manage lifetime; `CONFIG_PROC_FS` controls whether object tracking functions are real or no-op stubs.

Risks and study notes: the compile-time split matters. Code that depends on internal object accounting silently becomes inert without `CONFIG_PROC_FS`, so fdinfo behavior is configuration-dependent. `I915_LAST_UABI_ENGINE_CLASS` is derived from the uAPI enum and sizes `past_runtime[]`.
