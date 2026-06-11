# Research: sources/bpf-next/drivers/iommu/generic_pt/fmt/defs_amdv1.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/fmt/defs_amdv1.h`
Purpose: minimal type/attribute definitions required before instantiating the AMDv1 format. Important symbols are `pt_vaddr_t`, `pt_oaddr_t`, and `struct amdv1pt_write_attrs { descriptor_bits, gfp; }`. Integration role: this header standardizes the format’s address widths and write-attribute payload so generic code can stay templated. Study note: almost all real behavior lives in `amdv1.h`; this file is the type shim.
