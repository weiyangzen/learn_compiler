# Research: sources/bpf-next/arch/alpha/include/asm/gct.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/gct.h`
Purpose: Galaxy Configuration Tree node layout and search interface. Key symbols: `gct6_node`, `gct6_search_struct`, `GCT_NODE_PTR()`, `gct6_find_nodes()`. Depends on `hwrpb` FRU offset knowledge; role is walking firmware-provided topology/configuration data. Risks/study: `GCT_NODE_PTR()` does pointer arithmetic off `hwrpb`, so corrupted firmware metadata would be dangerous.
