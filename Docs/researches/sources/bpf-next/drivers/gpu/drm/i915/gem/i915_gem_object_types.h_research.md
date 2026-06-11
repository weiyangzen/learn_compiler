# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_object_types.h

Source group: `group-001672-48e7b9760ab2`
Grouped report: `Docs/researches/groups/group-001672-48e7b9760ab2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_object_types.h`
- Purpose: defines the core GEM object data model: backend ops, cache/mmap enums, mmap-offset structure, page-iterator cache, and the full `drm_i915_gem_object` layout.
- Important symbols: `struct drm_i915_gem_object_ops` backend vtable (`get_pages`, `put_pages`, `migrate`, `mmap_offset`, `mmap_ops`, etc.); `enum i915_cache_level`, `enum i915_map_type`, `enum i915_mmap_type`; `struct drm_i915_gem_object` fields for VMA tracking, LUT handles, mmap offsets, flags, PAT/cache state, domains, placement/region metadata, backing pages/mapping, userptr union data.
- Dependencies/configuration: pulls in DRM GEM, TTM BO, mmu notifier, active tracking, VMA resource, GT defines, and UAPI flags. `CONFIG_MMU_NOTIFIER` materially changes the object union contents and userptr support.
- Integration role: this is the ABI-adjacent internal schema every GEM path relies on. Execbuf, mmap, migration, cache management, display frontbuffering, and freeing all interpret fields defined here.
- Risks/study notes: comments are essential; many fields have strict lock or pinning requirements and some semantics depend on platform generation or whether PAT was user-set. This header is the best place to study object invariants before reading the implementation files.
