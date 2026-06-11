# Research: sources/bcc/libbpf-tools/tcptop.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcptop.bpf.c`
eBPF traffic aggregator for active TCP sessions. It attaches to `tcp_sendmsg` and `tcp_cleanup_rbuf`, filters by cgroup/PID/family, and accumulates bytes sent/received in `ip_map` keyed by PID/COMM/local+remote tuple. A visible risk is non-atomic mutation of shared `traffic_t` values in a normal hash map, so hot flows can lose increments under concurrency.
