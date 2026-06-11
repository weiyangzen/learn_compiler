# Research: sources/bpf-next/drivers/iommu/generic_pt/fmt/iommu_template.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/fmt/iommu_template.h`
Purpose: preprocessor template glue that turns one format header plus one common implementation into either a real module or a KUnit variant. Important symbols/macros: `PTPFX[_RAW]`, stringified format include selection (`PT_FMT_H`, `PT_DEFS_H`), and the conditional inclusion of `iommu_pt.h` vs KUnit headers. Integration role: this is the compile-time metaprogramming center of the generic PT subsystem. Risks/study notes: symbol mangling and include ordering are critical; format headers must provide the expected `pt_*` hooks before `pt_common.h` is included.
