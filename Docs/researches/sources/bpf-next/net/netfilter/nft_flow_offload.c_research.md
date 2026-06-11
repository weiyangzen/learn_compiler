# Research: sources/bpf-next/net/netfilter/nft_flow_offload.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_flow_offload.c`
Purpose: offload eligible established conntrack flows into an nft flowtable and mark them for hardware/software fast path. Important symbols are `nft_flow_offload_eval()`, eligibility filter `nft_flow_offload_skip()`, TCP liberalization in `flow_offload_ct_tcp()`, and flowtable binding via `priv->flowtable`. Dependencies/integration: depends on confirmed conntrack entries, route resolution (`nft_flow_route`), flowtable insertion, netdevice down notifier cleanup, and forward-hook validation only. Risks/study notes: the skip/eligibility logic is conservative and multi-cause; failures clear `IPS_OFFLOAD_BIT` and break, so tracing exact reject reasons is important when debugging “why not offloaded” cases.
