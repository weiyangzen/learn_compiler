# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_core.c

Source group: `group-004105-ee92248d646c`
Grouped report: `Docs/researches/groups/group-004105-ee92248d646c_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_core.c`
Purpose: IPVS data-plane core. It owns packet scheduling, connection creation, NAT/ICMP mangling, Netfilter hook entrypoints, resizable hash-table helpers, and per-netns/module lifecycle.

Important symbols/configuration:
- `ip_vs_schedule()` and `ip_vs_sched_persist()` create `ip_vs_conn` entries for normal and persistent services.
- `ip_vs_leave()` decides bypass vs ICMP unreachable when a service exists but no destination is usable.
- `ip_vs_in_hook()` and `ip_vs_out_hook()` are the main ingress/egress Netfilter hooks; `ip_vs_forward_icmp()` catches forwarded ICMP for fwmark cases.
- `ip_vs_rht_*` helpers implement RCU-friendly resizable hash tables with seqcounts, bucket bit-locks, load-factor thresholds, and two-table transitions during resize.
- `ip_vs_nat_icmp()` / `_v6()`, `ip_vs_in_icmp()` / `_v6()`, `ip_vs_out_icmp()` / `_v6()` handle related ICMP/ICMPv6 translation.
- Hook registration is split by AF in `ip_vs_ops4[]` / `ip_vs_ops6[]`; IPv6 paths are heavily `#ifdef CONFIG_IP_VS_IPV6`.

Dependencies and integration:
- Depends on protocol callbacks from `struct ip_vs_protocol` (`conn_in_get`, `conn_out_get`, `state_transition`, `snat_handler`, `conn_schedule`).
- Uses service/scheduler/destination objects managed by control-plane code and connection objects from the connection layer.
- Integrates with Netfilter, routing (`ip_route_me_harder`, `ip6_route_me_harder`), defragmentation, conntrack/notrack, and per-CPU stats.
- Exports core symbols for schedulers/protocol helpers and registers per-netns state plus module init/exit.

Risks:
- Concurrency is subtle: RCU + seqcount + bucket locks + resizer transitions can cause reader retries and duplicate observations for walkers.
- Many paths mutate skb contents after fragment handling and `skb_ensure_writable()`: easy area for checksum or header-offset bugs.
- ICMP/tunnel handling has several protocol-specific branches; wrong embedded-header interpretation would misroute error traffic.
- `ip_vs_proto_name()` uses a static buffer for unknown protocols, so callers must not assume thread-safe stable storage.

Study notes:
- Trace `ip_vs_in_hook()` first; it shows the full request path: existing conn lookup, reuse/reschedule logic, scheduling, stats, state update, transmit.
- Then follow `ip_vs_out_hook()` for reply SNAT and real-server-initiated UDP handling.
- The `*ignored` contract in `ip_vs_schedule()` is important for understanding when callers should accept, drop, or emit ICMP.
