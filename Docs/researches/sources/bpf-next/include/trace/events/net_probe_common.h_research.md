# Research: sources/bpf-next/include/trace/events/net_probe_common.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/net_probe_common.h`
- Purpose: helper macro library for network tracepoints to materialize IPv4/IPv6 socket and skb endpoint addresses/ports.
- Important symbols: `TP_STORE_ADDR_PORTS[_V4]`, `TP_STORE_ADDRS`, `TP_STORE_V4MAPPED`, and skb variants.
- Dependencies/integration: used by headers like `mptcp.h`; behavior is configuration-sensitive under `CONFIG_IPV6`.
- Risk/study note: purely preprocessor infrastructure, but correctness matters because many network trace schemas rely on these macros for ABI-visible address layout.
