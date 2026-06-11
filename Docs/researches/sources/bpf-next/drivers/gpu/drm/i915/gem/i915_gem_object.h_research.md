# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_object.h

Source group: `group-001672-48e7b9760ab2`
Grouped report: `Docs/researches/groups/group-001672-48e7b9760ab2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_object.h`
- Purpose: primary public GEM object API for i915, exposing object lifecycle, locking, mapping, page access, coherency/domain transitions, migration, and many inline state predicates.
- Important symbols: `struct drm_i915_gem_object` accessors and locking helpers (`i915_gem_object_lookup`, `lock`, `unlock`, `pin_pages`, `pin_map`, `prepare_read/write`, `set_to_{wc,gtt,cpu}_domain`); `__start_cpu_write()` is the inline domain update primitive; many state predicates encode policy (`is_proxy`, `is_framebuffer`, `is_readonly`, `has_struct_page`, `has_iomem`, `is_userptr`).
- Dependencies/configuration: includes GEM/DRM, region, GTT, ww-locking, and VMA types. `CONFIG_MMU_NOTIFIER` gates userptr support. Many helpers require the reservation lock or page pinning.
- Integration role: this is the contract layer used throughout GEM, execbuf, mmap, display, and memory-region code to manipulate BOs safely and consistently.
- Risks/study notes: many helpers are intentionally lock-sensitive; misuse outside required lock/pin contexts can race migration or page backing changes. The header also exposes subtle coherence/domain invariants, so it is a key map for understanding the rest of the subsystem.
