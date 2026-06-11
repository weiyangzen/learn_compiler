# Research: sources/bpf-next/net/netfilter/nft_reject_netdev.c

Source group: `group-004114-55e6d469c144`
Grouped report: `Docs/researches/groups/group-004114-55e6d469c144_research.md`

## `sources/bpf-next/net/netfilter/nft_reject_netdev.c`
- Purpose: netdev-family reject implementation that synthesizes L2-framed IPv4/IPv6 reject packets on ingress and then drops the original packet.
- Important symbols: `nft_reject_queue_xmit()`, per-protocol send helpers, `nft_reject_netdev_eval()`, `nft_reject_netdev_validate()`, `nft_reject_netdev_type`.
- Dependencies/integration: uses Ethernet header access, `dev_hard_header()`, `dev_queue_xmit()`, netdev ingress hook validation, and IPv4/IPv6 reject skb constructors from nf_reject helpers.
- Risks: only works sensibly for Ethernet packets; broadcast/multicast destinations are explicitly ignored; non-IP ethertypes are silently dropped because there is no reject encoding.
- Study notes: unlike inet reject, this path must rebuild the L2 header before transmission, so Ethernet source/destination handling is part of the logic.
