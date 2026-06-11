# Research: sources/bpf-next/drivers/iommu/generic_pt/pt_defs.h

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/pt_defs.h`
Purpose: foundational types, feature gating, range/entry state structs, atomic table-install helpers, log2 wrappers, and top-of-table encoding. Important symbols are `struct pt_range`, `struct pt_state`, `PT_SUPPORTED_FEATURES`, `pt_feature()/pts_feature()`, `pt_table_install64/32()`, the VA/OA log2 helper aliases, and `_pt_top_set()`/`pt_top_set_level()`. Integration role: this is the lowest shared layer consumed by both formats and the generic engine. Risks/study notes: debug builds widen supported features to stress the code, and several invariants rely on non-tearing combined storage of top pointer plus top level in `common->top_of_table`.
