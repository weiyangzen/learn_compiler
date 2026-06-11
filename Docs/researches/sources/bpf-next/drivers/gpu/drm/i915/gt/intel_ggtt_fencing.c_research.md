# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ggtt_fencing.c

Source group: `group-001676-20f78ccf60da`
Grouped report: `Docs/researches/groups/group-001676-20f78ccf60da_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_ggtt_fencing.c`
- Purpose: manages legacy GGTT fence registers used for tiled detiling semantics, including fence programming, allocation/stealing, revoke/restore, and swizzling detection/fixup.
- Important symbols/configuration: per-gen fence writers (`i830_write_fence_reg`, `i915_write_fence_reg`, `i965_write_fence_reg`), `fence_update()`, `__i915_vma_pin_fence()`, `i915_reserve_fence()`, `intel_ggtt_restore_fences()`, and swizzling helpers (`detect_bit_6_swizzle`, `i915_gem_object_do_bit_17_swizzle`, `i915_gem_object_save_bit_17_swizzle`).
- Fence management: fences live on `ggtt->fence_list`, can be pinned, stolen, or reserved for vGPU, and are lazily reprogrammed. `fence_update()` also synchronizes with GPU/CPU access by waiting active users, revoking mmaps, and optionally skipping HW writes when runtime suspended.
- Swizzling: the file detects platform/channel-dependent bit-6 swizzle mode from chipset registers, sets driver quirks when unknown, and provides per-page bit-17 save/restore logic by physically swapping 64-byte chunks.
- Dependencies: GGTT VM/VMA/object structures, runtime PM and uncore access, display pending flip tracking, vGPU availability registers, and platform memory-controller registers.
- Integration role: older tiled-display/render paths still depend on these fence registers; the swizzle state also feeds GEM tiling behavior and object pinning policy.
- Risks: fence state touches CPU mappings, GPU activity, and runtime suspend simultaneously. The swizzle code deliberately lies to userspace when hardware state is uncertain and compensates with `GEM_QUIRK_PIN_SWIZZLED_PAGES`, so behavior under odd memory topologies is defensive rather than exact.
- Study notes: the two main threads are independent: fence register lifecycle and tiling swizzle handling. For fence allocation behavior, follow `fence_find()` plus `__i915_vma_pin_fence()`.
