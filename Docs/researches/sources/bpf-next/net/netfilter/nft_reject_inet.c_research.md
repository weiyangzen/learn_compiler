# Research: sources/bpf-next/net/netfilter/nft_reject_inet.c

Source group: `group-004114-55e6d469c144`
Grouped report: `Docs/researches/groups/group-004114-55e6d469c144_research.md`

## `sources/bpf-next/net/netfilter/nft_reject_inet.c`
- Purpose: inet-family evaluator for `reject`, emitting IPv4 or IPv6 unreachable/TCP reset replies based on the actual packet family and then dropping the packet.
- Important symbols: `nft_reject_inet_eval()`, `nft_reject_inet_validate()`, `nft_reject_inet_type`.
- Dependencies/integration: reuses shared reject init/dump/policy from `nft_reject.c` and calls IPv4/IPv6 reject helpers such as `nf_send_unreach()`, `nf_send_reset()`, `nf_send_unreach6()`, `nf_send_reset6()`.
- Risks: behavior depends on `nft_pf(pkt)` at runtime, so inet chains may still branch into family-specific paths; unsupported cases just fall through to `NF_DROP`.
- Study notes: this variant allows `NF_INET_INGRESS` in validation, unlike the generic helper’s narrower hook set.
