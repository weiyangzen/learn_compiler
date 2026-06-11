# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ecmp_failover.sh

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ecmp_failover.sh`
- Purpose: shell selftest for TCP flow failover between equal-cost routes after carrier loss on the active path.
- Important configuration: dual veth ECMP topology between `client` and `server` namespaces; loopback dummy addresses on both ends; client disables route-refresh interference via `net.ipv4.tcp_retries1=100` and enables `ignore_routes_with_linkdown=1` on both IPv4 and IPv6 interfaces.
- Flow: `setup_server()`/`setup_client()` create per-side ECMP routes; `tcp_ecmp_failover()` runs `socat` sender/receiver, captures traffic with `tcpdump`, infers the initially chosen ECMP leg from packet counts, then brings down the server-side peer device and checks that subsequent traffic appears on the surviving path.
- Dependencies: sources `forwarding/lib.sh`; requires `socat` and `tcpdump`; uses helper functions such as `setup_ns`, `tcpdump_start/stop/show/cleanup`, and `log_test`.
- Integration role: validates route-cache invalidation plus `RTNH_F_LINKDOWN` behavior under live TCP traffic for both IPv4 and IPv6.
- Risks/study notes: uses sleeps for listener readiness and traffic accumulation, so timing is heuristic; pass/fail is based on a packet-count threshold (`pkts >= 1000`) rather than deeper socket-state inspection.
