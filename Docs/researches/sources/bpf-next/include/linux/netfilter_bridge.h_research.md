# Research: sources/bpf-next/include/linux/netfilter_bridge.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter_bridge.h`
- Purpose: bridge-netfilter bridge-specific metadata accessors and fragmentation support glue.
- Key symbols: `nf_bridge_frag_data`, `br_handle_frame_finish()`, `br_drop_fake_rtable()`, `nf_bridge_info_*` accessors, `nf_bridge_in_prerouting()`.
- Dependencies/integration: conditionally compiled behind `CONFIG_BRIDGE_NETFILTER`; accesses skb extension `SKB_EXT_BRIDGE_NF`.
- Risks/study notes: most helpers become no-ops/stubs when bridge netfilter is disabled, so callers must tolerate absent metadata.
