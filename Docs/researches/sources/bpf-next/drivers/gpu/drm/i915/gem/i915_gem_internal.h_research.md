# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_internal.h

Source group: `group-001672-48e7b9760ab2`
Grouped report: `Docs/researches/groups/group-001672-48e7b9760ab2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_internal.h`
- Purpose: declarations for creating internal/volatile GEM objects.
- Important symbols: `i915_gem_object_create_internal()` and the lower-level `__i915_gem_object_create_internal()` with custom ops.
- Dependencies/configuration: only forward declarations and `phys_addr_t`-sized creation interface.
- Integration role: exposes the internal-object backend to other GEM/GT code without exporting implementation details.
- Risks/study notes: the split API signals a common pattern: default internal ops vs specialized internal object types that reuse the same allocation/init flow.
