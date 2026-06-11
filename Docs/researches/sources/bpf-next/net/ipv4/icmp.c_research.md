# Research: sources/bpf-next/net/ipv4/icmp.c

Source group: `group-004064-650bb1264e15`
Grouped report: `Docs/researches/groups/group-004064-650bb1264e15_research.md`

## `sources/bpf-next/net/ipv4/icmp.c`
- Purpose: ICMPv4 protocol implementation for transmit, receive, error delivery, echo handling, rate limiting, RFC 4884 extensions, and per-net initialization.
- Important symbols: `struct icmp_bxm` is the transmit assembly buffer; `icmp_err_convert[]` maps ICMP unreachable codes to socket errors; `icmp_global_allow()/icmp_global_consume()` implement global token-bucket limiting; `icmp_reply()` and `__icmp_send()` are the main send paths; `icmp_rcv()` dispatches inbound traffic through `icmp_pointers[]`; `icmp_build_probe()` implements extended echo/probe replies.
- Dependencies/config: depends on per-CPU raw ICMP sockets (`ipv4_icmp_sk`), routing/XFRM, raw/ping socket error delivery, optional NAT-aware `icmp_ndo_send()`, and many `net->ipv4` sysctls for echo policy, rate limiting, PMTU handling, and ICMP extensions.
- Integration role: shared ICMP service layer for the IPv4 stack, both generating control traffic and feeding transport protocols with asynchronous errors via `inet_protos[*].err_handler`.
- Risks/study notes: the send path mixes BH-disabled per-CPU locking, routing lookups, and ratelimiting, so lock/ordering assumptions matter; ICMP error suppression rules are strict and spread across multiple checks; extension-object support is opt-in and only for selected error types; `icmp_rcv()` has special handling for extended echo because it sits outside the `NR_ICMP_TYPES` table.
