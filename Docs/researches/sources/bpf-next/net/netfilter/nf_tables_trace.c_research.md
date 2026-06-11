# Research: sources/bpf-next/net/netfilter/nf_tables_trace.c

Source group: `group-004112-f9e86042ce79`
Grouped report: `Docs/researches/groups/group-004112-f9e86042ce79_research.md`

## `sources/bpf-next/net/netfilter/nf_tables_trace.c`
Builds and sends nftables trace netlink events. `nft_trace_notify()` assembles `NFT_MSG_TRACE` messages with chain/table/rule metadata, verdict info, packet headers, device info, conntrack state, and policy decisions, while `nft_trace_init()` seeds per-packet trace IDs via siphash and sets `packet_dumped` state. It depends on `nfnetlink_has_listeners()`, `nfnetlink_send()`, `nf_ct_hook`, and the trace calls injected from `nf_tables_core.c`; risks/study notes: packet dumps are suppressed after `NF_STOLEN`, `rule` can be invalid for implicit returns, and size accounting must stay consistent with all optional attributes.
