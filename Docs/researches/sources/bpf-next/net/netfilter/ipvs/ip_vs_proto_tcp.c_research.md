# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_proto_tcp.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_proto_tcp.c`
Implements TCP scheduling entry, NAT rewriting with incremental checksum updates, TCP state tracking, app binding, and per-netns timeout/state-table setup. Important symbols include `tcp_conn_schedule`, fast and partial checksum updaters, `tcp_snat_handler`/`tcp_dnat_handler`, `tcp_csum_check`, the normal vs DOS-hardened state tables (`tcp_states`, `tcp_states_dos`), `tcp_timeout_change`, and `ip_vs_tcp_conn_listen`. Dependencies are extensive: skb parsing, IPv4/IPv6 checksum helpers, IPVS app mangling hooks, per-netns protocol data, and destination active/inactive counters. Integration role is central because many IPVS flows are TCP; biggest risks are state-machine correctness under odd flag combinations, checksum/offload interactions, and app helper rewrites changing payload length.
