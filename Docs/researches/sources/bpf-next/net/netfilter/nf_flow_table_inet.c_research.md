# Research: sources/bpf-next/net/netfilter/nf_flow_table_inet.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_flow_table_inet.c`
- Purpose: registers the IPv4, IPv6, and mixed `NFPROTO_INET` flowtable types and provides the mixed-family ingress hook.
- Important symbols: `nf_flow_offload_inet_hook()`, `nf_flow_rule_route_inet()`, `flowtable_inet`, `flowtable_ipv4`, `flowtable_ipv6`, module init/exit.
- Dependencies: shared flowtable core/offload code plus family-specific handlers `nf_flow_offload_ip_hook()`, `nf_flow_offload_ipv6_hook()`, `nf_flow_rule_route_ipv4()`, `nf_flow_rule_route_ipv6()`.
- Integration role: nftables sees these `nf_flowtable_type` registrations; the mixed hook peeks through VLAN and PPPoE encapsulation to dispatch to the correct IP family fast path.
- Risks: only IPv4/IPv6 payloads are handled; unsupported encapsulated protocols fall back to `NF_ACCEPT`; route action returns `-1` for unknown `l3proto`, so callers must treat it as unsupported.
- Study notes: this file is thin glue; the real behavior lives in `nf_flow_table_core.c`, `nf_flow_table_ip.c`, and `nf_flow_table_offload.c`.
