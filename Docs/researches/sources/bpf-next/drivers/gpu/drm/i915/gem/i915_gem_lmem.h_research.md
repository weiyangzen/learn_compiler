# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_lmem.h

Source group: `group-001672-48e7b9760ab2`
Grouped report: `Docs/researches/groups/group-001672-48e7b9760ab2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_lmem.h`
- Purpose: public LMEM helper declarations.
- Important symbols: exports `i915_gem_object_lmem_io_map()`, `i915_gem_object_is_lmem()`, LMEM creation helpers, and the page-size-forcing variant.
- Dependencies/configuration: forward declarations only.
- Integration role: gives GEM/display/GT callers a small LMEM-specific interface.
- Risks/study notes: header itself is thin; the semantic caveats live in the `.c` comments, especially around forced page size.
