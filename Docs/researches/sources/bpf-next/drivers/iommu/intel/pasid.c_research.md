# Research: sources/bpf-next/drivers/iommu/intel/pasid.c

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/intel/pasid.c`
Purpose: Owns Intel scalable-mode PASID table allocation, lookup, entry programming, invalidation, teardown, and context-table attachment for devices.

Important symbols/configuration: `intel_pasid_alloc_table/free_table/get_entry()`, `intel_pasid_setup_first_level/second_level/pass_through/nested()`, `intel_pasid_setup_dirty_tracking()`, `intel_pasid_tear_down_entry()`, `intel_pasid_setup_sm_context()/teardown_sm_context()`, plus invalidation helpers `pasid_cache_invalidation_with_pasid()` and `devtlb_invalidation_with_pasid()`.

Dependencies/integration/risks/study notes: Tied to VT-d scalable mode, ATS/PRI, device aliases, per-IOMMU domain IDs, and `iommu-pages` allocation helpers. Correctness hinges on spec-driven invalidation ordering around present-bit transitions and context changes; races are mitigated with `iommu->lock`, cache flushes, and atomic PDE installation. Main risks are stale PASID/devTLB state, kdump copied-context recovery, and mode-specific differences between RID_PASID, SVA, nested, and passthrough entries.
