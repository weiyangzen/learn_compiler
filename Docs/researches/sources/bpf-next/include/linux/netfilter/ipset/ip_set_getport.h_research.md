# Research: sources/bpf-next/include/linux/netfilter/ipset/ip_set_getport.h

Source group: `group-003791-d4683f621208`
Grouped report: `Docs/researches/groups/group-003791-d4683f621208_research.md`

## `sources/bpf-next/include/linux/netfilter/ipset/ip_set_getport.h`
Helper declarations for extracting L4 ports from skb data for ipset matches/targets.

- Important symbols: `ip_set_get_ip4_port()`, conditional `ip_set_get_ip6_port()`, and `ip_set_proto_with_ports()`.
- Configuration surface: IPv6 helper is a real extern only with `CONFIG_IP6_NF_IPTABLES`; otherwise it is an inline stub returning `false`.
- Dependencies: `sk_buff`, basic types, and uapi `in.h` protocol constants.
- Integration role: concrete ipset types can use this as a shared parser gate before building tuple-like keys involving ports.
- Risks: only a narrow protocol set is treated as port-bearing (`TCP`, `SCTP`, `UDP`, `UDPLITE`); callers must handle false returns and non-port protocols explicitly.
- Study notes: this header is intentionally thin; actual parsing behavior lives elsewhere.
