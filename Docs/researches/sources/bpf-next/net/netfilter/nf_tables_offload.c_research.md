# Research: sources/bpf-next/net/netfilter/nf_tables_offload.c

Source group: `group-004112-f9e86042ce79`
Grouped report: `Docs/researches/groups/group-004112-f9e86042ce79_research.md`

## `sources/bpf-next/net/netfilter/nf_tables_offload.c`
Translates nftables rules/chains into tc flower offload objects. `nft_flow_rule_create()` counts offloadable actions, allocates `nft_flow_rule`, runs each expression’s `ops->offload`, normalizes VLAN keys in `nft_flow_rule_transfer_vlan()`, and later installs/removes rules and blocks through `nft_flow_offload_rule()`, `nft_flow_block_chain()`, and commit/abort helpers. Dependencies are tc offload APIs (`flow_rule_alloc`, `TC_SETUP_CLSFLOWER`, `TC_SETUP_BLOCK`), nft transaction lists, and `NFPROTO_NETDEV` ingress-only constraints; risks/study notes: only specific priorities/policies are accepted, append/replace semantics are intentionally restricted, and cleanup paths must correctly unbind partially installed hardware state.
