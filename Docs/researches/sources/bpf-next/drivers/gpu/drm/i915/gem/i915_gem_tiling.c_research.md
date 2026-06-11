# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_tiling.c

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_tiling.c`
Implements tiling/fencing ABI and related kernel-side state. Key pieces are fence size/alignment calculators, tiling validation (`i915_tiling_ok()`), fence-preparation/unbind logic for GGTT VMAs, bit-17 swizzle detection, `i915_gem_object_set_tiling()`, and the set/get ioctls. Dependencies include GGTT fence support, framebuffer exclusion, object/VMA locks, swizzle quirks, and mmap GTT release; integration role is enforcing legacy X/Y tiled object constraints and keeping fence registers/GTT bindings coherent. Risks are legacy-platform-specific rules, user-visible ABI quirks that mask swizzle modes, and shrinkability side effects when pinning swizzled pages.
