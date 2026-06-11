# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_gvt_mmio_table.c

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_gvt_mmio_table.c`
- Purpose: enumerates the MMIO register regions that GVT snapshots/tracks for supported platforms.
- Important symbols: iterator helpers `MMIO_F`, `MMIO_D`, `MMIO_RING_*`; platform-specific walkers `iterate_generic_mmio()`, `iterate_bdw_only_mmio()`, `iterate_bdw_plus_mmio()`, `iterate_pre_skl_mmio()`, `iterate_skl_plus_mmio()`, `iterate_bxt_mmio()`; top-level `intel_gvt_iterate_mmio_table()`.
- Dependencies/configuration: massive dependency on display/GT register-definition headers and platform macros; callback-based consumer defined by `intel_gvt_mmio_table_iter`.
- Integration role: single source of truth for which MMIO addresses are included in initial-state save and tracking for GVT host support.
- Risks: register coverage is hand-maintained and platform-conditional; missing or wrong offsets can break virtualization state fidelity. The file assumes callbacks can handle large sequential regions.
- Study notes: read this as a declarative register inventory. The branching in `intel_gvt_iterate_mmio_table()` mirrors the supported-platform set in `intel_gvt.c`.
