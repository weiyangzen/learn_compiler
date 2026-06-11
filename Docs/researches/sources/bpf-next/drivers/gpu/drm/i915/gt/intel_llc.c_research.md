# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_llc.c

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_llc.c`
- Purpose: programs LLC/ring/IA frequency relationships used to optimize memory bandwidth and cache behavior on LLC-capable integrated platforms.
- Important symbols/configuration: `cpu_max_MHz()`, `get_ia_constants()`, `calc_ia_freq()`, `gen6_update_ring_freq()`, public entrypoints `intel_llc_enable()/disable()`. Decisions depend on `HAS_LLC`, `IS_DGFX`, `GRAPHICS_VER`, `IS_HASWELL`.
- Dependencies/integration: pulls CPU frequency policy, TSC fallback, uncore `DCLK`, RPS min/max raw GPU frequencies, and PCODE writes (`GEN6_PCODE_WRITE_MIN_FREQ_TABLE`).
- Risks/study notes: frequency math is generation-specific and unit-sensitive (50MHz, 100MHz, DDR-derived bandwidth units). On unsupported platforms it silently no-ops, so functional dependency is low but tuning correctness matters.
