# Research: sources/bpf-next/drivers/iommu/generic_pt/fmt/vtdss.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/fmt/vtdss.h`
Purpose: Intel VT-d second-stage format implementation for the generic PT engine. Important symbols are `VTDSS_FMT_*` bits, leaf/table tests via `VTDSS_FMT_PS`, software-bit support (`pt_sw_bit`), dirty-bit helpers, `vtdss_pt_iommu_set_prot()`, and top-level hardware export via `aw`. Dependencies are generic PT core, IOMMU flags, and VT-d semantics; integration role is the format backend used by Intel IOMMU code for second-stage tables. Risks/study notes: read-only mappings can be rejected under `PT_FEAT_VTDSS_FORCE_WRITEABLE` with a ratelimited errata message, and SW bits are packed into architecture-“ignored” fields.
