# Research: sources/bpf-next/net/netfilter/nft_payload.c

Source group: `group-004114-55e6d469c144`
Grouped report: `Docs/researches/groups/group-004114-55e6d469c144_research.md`

## `sources/bpf-next/net/netfilter/nft_payload.c`
- Purpose: implements the nftables `payload` expression for reading packet bytes and the setter variant for writing packet bytes, including inner-header extraction, VLAN header reconstruction, checksum updates, and limited hardware offload translation.
- Important symbols: `nft_payload_eval()`, `nft_payload_set_eval()`, `nft_payload_inner_eval()`, `nft_payload_inner_offset()`, `nft_payload_offload_*()`, `nft_payload_select_ops()`, `nft_payload_type`; config/state is carried in `struct nft_payload` and `struct nft_payload_set`.
- Dependencies/integration: tightly coupled to `sk_buff`, nft register parsing/dumping, netlink attrs `NFTA_PAYLOAD_*`, flow dissector offload keys, L4 helpers for TCP/UDP/GRE/IPIP, and checksum helpers for INET/SCTP; `select_ops` chooses fast-path ops for aligned small loads.
- Risks: many paths fail by setting `NFT_BREAK`, so malformed header state or fragmentation silently aborts rule evaluation; inner offset logic only supports a small tunnel/protocol set; VLAN emulation is split across copy/set paths and is easy to misread; checksum handling depends on `skb->ip_summed` state and protocol-specific constraints.
- Study notes: the file really contains three behaviors in one module: read payload, write payload, and offload lowering. The fast/normal ops are identical except for selection, so the optimization is in expression classification rather than separate eval logic.
