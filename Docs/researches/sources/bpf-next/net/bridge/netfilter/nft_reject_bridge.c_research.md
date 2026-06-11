# Research: sources/bpf-next/net/bridge/netfilter/nft_reject_bridge.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/nft_reject_bridge.c`
Purpose: nftables bridge-family `reject` expression that synthesizes IPv4/IPv6 ICMP unreachable or TCP reset responses for bridged packets, then drops the original frame.

Important symbols/configuration: `nft_reject_bridge_eval()` skips broadcast/multicast destinations, branches by Ethernet protocol and reject type, and ultimately sets `regs->verdict.code = NF_DROP`; helper send routines build L3 rejects and then prepend/restore the Ethernet header with `nft_reject_br_push_etherhdr()`.

Dependencies and integration: reuses generic nft reject init/dump/policy plus IPv4/IPv6 reject skb builders; uses `br_forward(br_port_get_rcu(dev), ...)` to emit the response back through the bridge datapath; validation limits use to bridge prerouting or local-in.

Risks: only IPv4/IPv6 are explicitly rejectable; everything else silently degrades to drop; correctness depends on rebuilding Ethernet and VLAN metadata exactly enough for bridge forwarding.

Study notes: this is “L3 reject message generation wrapped for a bridge L2 context.”
