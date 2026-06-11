# Research: sources/bpf-next/net/core/utils.c

Source group: `group-004053-f92d75992b36`
Grouped report: `Docs/researches/groups/group-004053-f92d75992b36_research.md`

## `sources/bpf-next/net/core/utils.c`
- Purpose: miscellaneous network-core utilities for ratelimiting, IPv4/IPv6 text parsing, sockaddr construction with scope handling, wildcard-address checks, and checksum adjustment helpers.
- Important symbols: `net_ratelimit`; parsers `in_aton`, `in4_pton`, `in6_pton`, `inet_pton_with_scope`; helpers `inet_addr_is_any`, `inet_proto_csum_replace4`, `inet_proto_csum_replace16`, `inet_proto_csum_replace_by_diff`.
- Dependencies: generic kernel string/parsing helpers, IPv6 address typing, netdevice lookup for scoped link-local IPv6, checksum helpers, skb checksum mode.
- Integration role: shared utility layer used by broader networking code without requiring direct dependency on full protocol stacks for every consumer.
- Risks: parser state machines are strict and easy to misuse if delimiters/lengths are wrong; `inet_pton_with_scope()` only resolves IPv6 scope when link-local and may fall back from interface name to numeric scope id.
- Study notes: `in6_pton()` is the densest part here; checksum helpers differ subtly depending on `CHECKSUM_PARTIAL` vs `CHECKSUM_COMPLETE` and whether pseudoheader updates are involved.
