# Research: sources/bpf-next/net/ipv6/ioam6.c

Source group: `group-004078-eb50c7a0684b`
Grouped report: `Docs/researches/groups/group-004078-eb50c7a0684b_research.md`

## `sources/bpf-next/net/ipv6/ioam6.c`
- Purpose: IPv6 IOAM control plane and trace data filling: manages IOAM namespaces and schemas, exposes them via generic netlink, emits IOAM events, and fills trace option data in packets.
- Important symbols: rhashtables `namespaces`/`schemas`, genl ops `ioam6_genl_addns/delns/addsc/delsc/ns_set_schema`, `ioam6_event()`, `ioam6_trace_compute_nodelen()`, `ioam6_fill_trace_data()`.
- Dependencies/config: uses per-net storage `ioam6_pernet_data`, generic netlink family `ioam6_genl_family`, optional `CONFIG_IPV6_IOAM6_LWTUNNEL`, qdisc stats, device IPv6 config IDs, and RCU for namespace<->schema associations.
- Integration role: this is the shared IOAM6 state manager. Tunnel/forwarding code can query `ioam6_namespace()` and call `ioam6_fill_trace_data()` to append live node metadata into a preallocated trace block.
- Risks: namespace/schema association is single-reference in each direction, so rebinding one side can silently detach another; many trace fields are stubbed as unavailable; `__ioam6_fill_trace_data()` assumes `skb_dst_dev_rcu(skb)` is non-NULL.
- Study notes: bit-based trace filling is explicit and easy to map to IOAM trace-type bits; opaque snapshot support (`bit22`) prepends schema header and optional schema payload, but `nodelen` intentionally excludes that extra schema area.
