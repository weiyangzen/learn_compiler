# Research: sources/bpf-next/include/net/netns/flow_table.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/flow_table.h`
Defines per-netns flow-table statistics storage via `struct netns_ft` and `struct nf_flow_table_stat`. It exists to back the macros in `nf_flow_table.h`, so code using those macros implicitly depends on this per-cpu allocation being present.
