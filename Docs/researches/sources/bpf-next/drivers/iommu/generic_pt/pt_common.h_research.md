# Research: sources/bpf-next/drivers/iommu/generic_pt/pt_common.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/pt_common.h`
Purpose: canonical API contract for generic PT formats, layered after the format header so it can build defaults and type-safe helpers around format-supplied hooks. Important content is the documented `pt_*` interface, helper implementations like `pt_can_have_table()`, `pt_entry_oa_lg2sz()`, `pt_entry_oa_exact()`, `pt_table_oa_lg2sz()`, `pt_table_ptr()`, and `pt_load_entry()`. Integration role: this header defines what every format must implement or inherit, and it is the best overview of the subsystem’s vocabulary and semantics. Study note: the comments are unusually rich and worth reading first before the more macro-heavy lower layers.
