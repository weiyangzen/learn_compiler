# Research: sources/bpf-next/include/net/netfilter/nf_tables.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nf_tables.h`
This is the central nftables kernel header: it defines packet context (`nft_pktinfo`), register/data model, verdicts, expressions, sets, chains, tables, objects, flowtables, tracing, per-net state, and the transaction/generation machinery for control-plane updates. It integrates tightly with netlink and flow offload, and the main study risks are the packed bitfields/alignment constraints, RCU plus generation-mask rules, byte-offset-based set extensions, and the fact that control-plane transaction state and datapath objects are intentionally interleaved in the same types.
