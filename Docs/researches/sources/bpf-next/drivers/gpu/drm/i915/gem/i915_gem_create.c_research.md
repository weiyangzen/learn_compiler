# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_create.c

Source group: `group-001671-6527be1a86d5`
Grouped report: `Docs/researches/groups/group-001671-6527be1a86d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_create.c`
Purpose: object creation path for dumb buffers, legacy `GEM_CREATE`, and extended `GEM_CREATE_EXT` with memory-region, protected-content, and PAT extensions. Important symbols are `__i915_gem_object_create_user_ext()`, `object_set_placements()`, `i915_gem_publish()`, `set_placements()`, `ext_set_protected()`, `ext_set_pat()`, and `i915_gem_create_ext_ioctl()`; dependencies include memory-region lookup, PXP capability checks, user-extension parsing, and GEM object allocation/init. Integration role is userspace buffer-object instantiation and placement policy enforcement; risks are placement validation subtleties, CPU-access extension rules that require system-memory spill support, and feature-gated PAT/protected-content behavior that is easy to misuse from userspace.
