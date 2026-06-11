# Research: sources/bpf-next/include/linux/interconnect-provider.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/interconnect-provider.h`
Purpose: provider-side interconnect framework API and topology model.  
Important symbols: `icc_node_data`, `icc_onecell_data`, `struct icc_provider`, `struct icc_node`, graph/xlate helpers, standard aggregation, node/provider registration APIs, and CONFIG_INTERCONNECT stubs.  
Dependencies/integration: used by SoC interconnect controller drivers to register nodes, links, bandwidth aggregation, and DT translation.  
Risks/study notes: aggregation and `set()` semantics are provider-defined; inter-provider behavior depends on `inter_set`, and disabled-config stubs return various `-ENOTSUPP`/`ERR_PTR` values that callers must handle.
