# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_vma_types.h

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_vma_types.h`
- Purpose: defines `struct i915_vma`, VMA flag packing, and compile-time invariants for GTT view union layout.
- Important symbols: `assert_i915_gem_gtt_types()` enforces that partial/rotated/remapped view union layouts stay memcmp-safe; `struct i915_vma` contains DRM MM node, VM/object pointers, page/iomap/fence state, view, active tracking, `pages_count`, and list/rb-tree links.
- Dependencies/configuration: depends on GEM object types, DRM MM, GTT view types, and `i915_vma_resource`.
- Integration role: canonical shared layout used by VMA implementation, callers, and selftests.
- Risks: `flags` packs pin count and state bits in one atomic; `pages_count` also encodes bias/active binds. Any change here has cross-file consequences in inline helpers and accounting math.
- Study notes: the big conceptual split is between allocation metadata (`node`, `guard`, `size`), runtime state (`flags`, `active`, `resource`), and view-specific mapping (`gtt_view`, `pages`).
