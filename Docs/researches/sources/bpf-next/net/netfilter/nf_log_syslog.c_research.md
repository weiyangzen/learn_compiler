# Research: sources/bpf-next/net/netfilter/nf_log_syslog.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_log_syslog.c`
- Purpose: built-in syslog-format logger backend for ARP, IPv4, IPv6, bridge, and netdev traffic.
- Important symbols: `nf_log_allowed()`, `nf_log_dump_tcp_header()`, `dump_ipv4_packet()`, `dump_ipv6_packet()`, `nf_log_ip_packet()`, `nf_log_ip6_packet()`, `nf_log_netdev_packet()`, logger instances `nf_arp_logger`, `nf_ip_logger`, `nf_ip6_logger`, `nf_netdev_logger`, `nf_bridge_logger`.
- Configuration: honors `sysctl_nf_log_all_netns`; uses `NF_LOG_DEFAULT_MASK` and optional log flags to include MAC decode, UID/GID, TCP sequence/options, IP options.
- Dependencies: `nf_log.c` registry/buffer API, packet header parsers, bridge helpers, IPv4/IPv6 protocol helpers.
- Integration role: concrete module that registers loggers globally and binds them as per-net defaults during pernet init.
- Risks: packet dumping is complex and truncation-sensitive; recursion for embedded ICMP payloads is intentionally limited; logging can expose metadata like UID/GID when enabled.
- Study notes: follow the call chain `nf_log_packet()` in `nf_log.c` -> logger `logfn` here -> formatted `printk`.
