# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_stolen.c

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_stolen.c`
Handles BIOS-reserved “stolen” memory as a GEM memory region and object backend. The file covers stolen-region discovery/reservation across many generations (`adjust_stolen()`, `init_reserved_stolen()` and per-platform register decoders), DRM MM allocation of stolen subranges, SG-table fabrication without `struct page` backing, and stolen GEM object creation/pinning via `i915_gem_object_get_pages_stolen()` and `_i915_gem_object_stolen_init()`. Dependencies span PCI resources, uncore register reads, GGTT, io mappings, LMEM vs SMEM differences, and display-facing `intel_display_stolen_interface`; integration role is both KMS/display reserved allocations and general private BO support in stolen memory. Risks are extremely platform-specific register interpretation, reserved-range correctness, direct CPU accessibility differences on DGFX/MTL, and the fake-SG representation hiding lack of `struct page` backing.
