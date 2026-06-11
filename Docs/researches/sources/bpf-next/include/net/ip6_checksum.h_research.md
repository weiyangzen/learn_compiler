# Research: sources/bpf-next/include/net/ip6_checksum.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/ip6_checksum.h`
- Purpose: IPv6 pseudo-header and transport checksum helpers.
- Important symbols: `csum_ipv6_magic()`, `ip6_compute_pseudo()`, TCP/UDP checksum builders (`tcp_v6_check`, `__tcp_v6_send_check`, `tcp_v6_gso_csum_prep`, `udp_v6_check`, `udp6_set_csum`).
- Dependencies/integration: layered on IPv6 and skb transport-header conventions; used in normal transmit and GSO preparation.
- Risks/study notes: GSO prep zeroes `payload_len` and seeds TCP checksum for later segmentation; callers must distinguish pseudo-header seed setup from final checksum completion.
