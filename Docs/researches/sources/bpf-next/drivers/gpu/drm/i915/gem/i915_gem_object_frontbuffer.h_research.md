# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_object_frontbuffer.h

Source group: `group-001672-48e7b9760ab2`
Grouped report: `Docs/researches/groups/group-001672-48e7b9760ab2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_object_frontbuffer.h`
- Purpose: declares the GEM frontbuffer wrapper type and lightweight lookup/flush helpers.
- Important symbols: `struct i915_frontbuffer` wraps `intel_frontbuffer`, `i915_active`, `kref`, and backpointer to object; inline `i915_gem_object_frontbuffer_{flush,invalidate}` fast-path on `rcu_access_pointer`; `i915_gem_object_frontbuffer_lookup()` does RCU+kref-safe lookup.
- Dependencies/configuration: depends on display frontbuffer types and GEM object types.
- Integration role: provides the low-overhead interface used by domain/display/object code to test, look up, and notify object frontbuffers without pulling full implementation details.
- Risks/study notes: lookup logic retries if the pointer changes after `kref_get_unless_zero()`, so consumers get a stable referenced object.
