# Research: sources/bpf-next/drivers/iommu/generic_pt/fmt/amdv1.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/fmt/amdv1.h`
Purpose: AMD IOMMU v1 format definition for the generic PT engine, including leaf/table encoding, contiguous-page handling, dirty tracking, and IOMMU-specific protection/hardware-info helpers. Important symbols: `AMDV1PT_FMT_*` bit definitions, `pt_*` overrides such as `amdv1pt_load_entry_raw()`, `amdv1pt_install_leaf_entry()`, `amdv1pt_entry_num_contig_lg2()`, and `amdv1pt_iommu_fmt_init()`. Dependencies include AMD SME encryption helpers, generic PT macros, and Linux IOMMU protections; integration role is providing the format-specific inlines consumed by `iommu_template.h`/`iommu_pt.h`. Risks/study notes: it has special selftest geometry via `AMDV1_IOMMUFD_SELFTEST`, encodes large contiguous mappings using OA low-bit patterns, and uses cmpxchg-based dirty-bit mutation for concurrency.
