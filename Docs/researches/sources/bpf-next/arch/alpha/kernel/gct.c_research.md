# Research: sources/bpf-next/arch/alpha/kernel/gct.c

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/gct.c`
Purpose: recursive walker for GCT v6 firmware tree nodes with type/subtype-based callbacks.
Important symbols: `gct6_find_nodes`, `GCT_NODE_MAGIC`, `GCT_NODE_PTR`, `gct6_search_struct`.
Dependencies/integration: depends on GCT node/search structure definitions in `asm/gct.h`; callback dispatch is externalized via `wanted->callout`.
Risks/study notes: traversal order is sibling-first then child; validation is minimal beyond the root node magic, so malformed next/child links could recurse badly if firmware data is corrupt.
