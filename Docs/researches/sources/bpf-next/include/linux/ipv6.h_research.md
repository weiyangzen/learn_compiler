# Research: sources/bpf-next/include/linux/ipv6.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/ipv6.h`
Purpose: major internal IPv6 header defining per-device config, skb helpers, control-block layout, and IPv6 socket-private state. Important symbols: `struct ipv6_devconf`, `ipv6_hdr()`/`inner_ipv6_hdr()`/`ipipv6_hdr()`, payload length helpers with GSO fallback, `struct inet6_skb_parm`/`IP6CB`, `struct ipv6_pinfo`, `{raw,udp,tcp}6_sock`, and `inet6_sk()`/`ipv6_only_sock()` helpers. Dependencies/config: UAPI IPv6, TCP/UDP, inet sockets, many `CONFIG_IPV6*` feature gates, and cacheline grouping macros; integration role spans fast-path packet parsing and per-socket state. Risks/study notes: layout warnings for `{raw,udp,tcp}6_sock` are ABI-sensitive within kernel subsystems, and several helpers change behavior when IPv6 or L3 master support is disabled, so config-dependent codepaths are important.
