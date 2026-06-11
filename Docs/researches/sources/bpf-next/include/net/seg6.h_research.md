# Research: sources/bpf-next/include/net/seg6.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/seg6.h`
- Purpose: core SRv6 header for checksum adjustment helpers, per-net SRv6 data, and major SRH processing entry points.
- Important symbols: `update_csum_diff4()`, `update_csum_diff16()`, `struct seg6_pernet_data`, `seg6_pernet()`, init/exit hooks, SRH validation/lookup/encap functions, and `seg6_get_daddr()`.
- Dependencies/integration: depends on IPv6, netns storage, optional `CONFIG_IPV6_SEG6_HMAC`, and optional lwtunnel/local support via config-gated init stubs.
- Risks: checksum helpers mutate skb checksum incrementally and assume correct old/new address input. `seg6_get_daddr()` relies on `inet6_skb_parm` flag/offset correctness.
- Study notes: read this as the shared substrate for multiple SRv6 feature modules; most logic is delegated to out-of-line implementations.
