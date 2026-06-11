# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_mocs.c

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_mocs.c`
- Purpose: defines and programs platform-specific MOCS/L3CC tables that map software cache-policy indices to engine/global hardware registers.
- Important symbols/configuration: `drm_i915_mocs_entry`, `drm_i915_mocs_table`, many per-platform tables (`skl_mocs_table`, `tgl_mocs_table`, `mtl_mocs_table`, etc.), `get_mocs_settings()`, `intel_mocs_init()`, `intel_mocs_init_engine()`, `intel_set_mocs_index()`.
- Dependencies/integration: uses GT/engine/uncore/MMIO register writers, MCR multicast on newer platforms, and publishes chosen uncached/writeback indices via `gt->mocs`.
- Risks/study notes: these tables are effectively ABI for userspace-visible MOCS indices on many platforms. Reserved/unused-entry fallback policy differs by generation, and some tables intentionally encode “never use” but still must be programmed.
