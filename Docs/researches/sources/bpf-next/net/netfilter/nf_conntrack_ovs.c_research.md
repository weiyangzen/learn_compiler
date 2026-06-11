# Research: sources/bpf-next/net/netfilter/nf_conntrack_ovs.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_ovs.c`
- Purpose: exported helper utilities for OVS/TC conntrack paths: invoke application helpers, attach helpers, trim network-layer padding, and defragment packets before higher-layer tracking.
- Important symbols/config: `nf_ct_helper()`, `nf_ct_add_helper()`, `nf_ct_skb_network_trim()`, `nf_ct_handle_fragments()`. `CONFIG_NF_NAT` gates NAT-helper acquisition; `CONFIG_NF_DEFRAG_IPV6` gates IPv6 fragment gather.
- Dependencies/integration: uses conntrack helper extension state (`nfct_help()`), seq-adjust (`nf_ct_seq_adjust()`), IPv4/IPv6 header walkers, and defrag engines (`ip_defrag`, `nf_ct_frag6_gather`). Exported GPL symbols make this a utility layer rather than a standalone hook owner.
- Risks/study notes: `proto` is reused as both family and L4 protocol inside `nf_ct_helper()`, which is easy to misread. IPv6 helper dispatch silently accepts packets when extension-header parsing fails. Fragment handling transfers ownership semantics to callers via `0`/`-EINPROGRESS`/other-error contract and may free `skb` on failure.
