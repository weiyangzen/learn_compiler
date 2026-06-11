# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_file_private.h

Source group: `group-001689-deb7916080f5`
Grouped report: `Docs/researches/groups/group-001689-deb7916080f5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_file_private.h`
Purpose and integration: defines `struct drm_i915_file_private`, the per-DRM-file state attached in `i915_gem_open()` and later reclaimed in `i915_driver_postclose()`.

Important symbols/config: fields include owning `i915`, `file/rcu` union for deferred free, `proto_context_lock`, `proto_context_xa`, `context_xa`, `vm_xa`, engine selection state, hang-ban accounting (`ban_score`, `hang_timestamp`), and `client` pointer to `i915_drm_client`. The long comments explain the proto-context design that delays full GEM context creation until first real use.

Risks and study notes: the proto-context mechanism is a key race-avoidance pattern for mutable context parameters; the global `proto_context_lock` intentionally serializes all proto-context operations. The `file/rcu` union explains why postclose uses `kfree_rcu()` rather than immediate free.
