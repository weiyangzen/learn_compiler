# Research: sources/bpf-next/net/ipv6/exthdrs_offload.c

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/exthdrs_offload.c`
- Purpose: registers routing, destination-options, and hop-by-hop headers as IPv6 GSO extension-header offload types.
- Important symbols: three static `net_offload` descriptors with `INET6_PROTO_GSO_EXTHDR`, plus `ipv6_exthdrs_offload_init()` registration/unwind logic.
- Dependencies: IPv6 offload registration API from `ip6_offload.h` / `inet6_add_offload()`.
- Integration role: tiny glue layer so the offload/GSO stack treats these IPv6 extension headers correctly during segmentation.
- Risks: minimal logic here; main concern is registration ordering and unwind correctness if one add fails.
- Study notes: this file is intentionally narrow; its meaning is mostly in the flag value and the protocol numbers it binds.
