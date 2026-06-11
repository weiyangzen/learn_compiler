# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power_map.c

Source group: `group-001654-e6ba7b10e23d`
Grouped report: `Docs/researches/groups/group-001654-e6ba7b10e23d_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_power_map.c`
- Purpose: declarative platform map from logical display power domains to concrete power-well descriptors/instances, plus runtime construction of the per-device `power_wells[]` array.
- Important symbols: macro DSL `I915_PW_DOMAINS`, `I915_DECL_PW_DOMAINS`, `I915_PW_INSTANCES`, `I915_PW`; platform descriptor lists like `skl_power_wells[]`, `tgl_power_wells[]`, `xelpd_power_wells[]`; builder functions `__set_power_wells()` and `intel_display_power_map_init()`.
- Structure: most of the file is static data. Each platform family declares domain lists, then power-well descriptors referencing ops from `intel_display_power_well.c`, request/status indices, IDs, fuse flags, IRQ-pipe masks, and special flags such as `is_tc_tbt` or `fixed_enable_delay`.
- Dependencies: includes the power-well interface/types, display platform detection macros (`DISPLAY_VER`, `DISPLAY_VERx100`, platform flags), and `kzalloc_objs`.
- Integration role: `intel_power_domains_init()` calls `intel_display_power_map_init()`, which selects one platform descriptor set and materializes `power_domains->power_wells`; later get/put code depends on the resulting domain bitmaps and ordering.
- Runtime logic: `init_power_well_domains()` expands a domain list into a bitmap, with a zero-length list meaning “all domains” and `NULL` meaning “none.” `__set_power_wells()` also validates duplicate `i915_power_well_id` use via a local bitmask.
- Risks: ordering is critical. The file comment notes enable order is low-to-high index and disable order reverses it, so platform lists encode dependency order implicitly. Data errors here would corrupt the whole refcount/power sequencing model.
- Study notes: this is best read as platform data, not algorithms. Focus on how a given generation groups domains into PW_2/PW_3/etc. and which instances receive unique IDs for direct lookup.
