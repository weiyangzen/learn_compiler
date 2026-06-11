# Research: sources/bpf-next/net/ipv4/gre_offload.c

Source group: `group-004064-650bb1264e15`
Grouped report: `Docs/researches/groups/group-004064-650bb1264e15_research.md`

## `sources/bpf-next/net/ipv4/gre_offload.c`
- Purpose: GRE-specific GSO/GRO support for IPv4, with optional IPv6 registration of the same offload callbacks.
- Important symbols: `gre_gso_segment()` unwraps outer GRE, segments the inner payload, then rebuilds outer headers and checksum state; `gre_gro_receive()` aggregates GRE flows with limited supported flags; `gre_gro_complete()` finalizes GRO state and sets `SKB_GSO_GRE`.
- Dependencies/config: uses generic GRO/GSO infrastructure, `gro_find_receive_by_type()`, `skb_mac_gso_segment()`, and GRE header definitions; registered by `gre_offload_init()` with `inet_add_offload()` and optionally `inet6_add_offload()`.
- Integration role: performance path for GRE-encapsulated traffic, especially forwarding/tunneling cases that would otherwise pay per-packet costs.
- Risks/study notes: only version-0 GRE with `GRE_KEY`/`GRE_CSUM` is supported for GRO; sequence/routing flags force flush/reject; GRE checksum over FOU/GUE is explicitly unsupported in GRO because the GRE header position is not stable enough for checksum tracking; the segmentation path mutates `skb` header layout aggressively, so unwind behavior on error is important.
