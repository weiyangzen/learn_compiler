# Research: sources/bpf-next/drivers/iommu/generic_pt/fmt/defs_x86_64.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/fmt/defs_x86_64.h`
Purpose: minimal x86_64/guest-translation type definitions for the templated PT code. Important symbols are 64-bit VA/OA types and `struct x86_64_pt_write_attrs`. Integration role: supports reuse of the common mapper/unmapper against x86-style page-table entries. Study note: no policy here; only sizing and attribute-carrier setup.
