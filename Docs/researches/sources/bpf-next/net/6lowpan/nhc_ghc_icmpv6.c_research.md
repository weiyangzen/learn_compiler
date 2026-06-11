# Research: sources/bpf-next/net/6lowpan/nhc_ghc_icmpv6.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/6lowpan/nhc_ghc_icmpv6.c`
- Purpose: declares RFC7400 ICMPv6 compression metadata.
- Important symbols: ID/mask `0xdf/0xff`, `ghc_icmpv6`, `NEXTHDR_ICMP`.
- Dependencies: `nhc.h`.
- Integration role: allows registry lookup by ICMPv6 next-header and by compressed-ID byte.
- Risks: no callbacks means inbound packets with this ID will warn and fail.
- Study notes: exact-mask `0xff` means full-byte ID match, unlike many extension handlers using `0xfe`.
