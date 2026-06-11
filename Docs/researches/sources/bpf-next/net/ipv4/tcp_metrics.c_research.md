# Research: sources/bpf-next/net/ipv4/tcp_metrics.c

Source group: `group-004073-e347cf43edd1`
Grouped report: `Docs/researches/groups/group-004073-e347cf43edd1_research.md`

## `sources/bpf-next/net/ipv4/tcp_metrics.c`
Purpose: per-destination TCP metrics cache plus generic-netlink control plane. It stores learned RTT/cwnd/reordering/Fast Open data and reuses it to seed future connections.

Important symbols/configuration:
- Cache record: `struct tcp_metrics_block`; Fast Open sidecar: `struct tcp_fastopen_metrics`.
- Lookup/update path: `tcp_get_metrics()`, `tcpm_new()`, `tcp_update_metrics()`, `tcp_init_metrics()`.
- Fast Open cache API: `tcp_fastopen_cache_get()` / `tcp_fastopen_cache_set()`.
- Netlink interface: `tcp_metrics_nl_family`, `tcp_metrics_nl_cmd_get()`, `tcp_metrics_nl_cmd_del()`, dump helpers.
- Hash sizing is boot-configurable via `tcpmhash_entries=`.

Dependencies/integration:
- Consumes `dst` metrics, inetpeer-style address objects, per-net namespaces, RCU, a global spinlock for mutation, and a seqlock for Fast Open fields.
- Called by TCP connection teardown/startup paths to persist or seed transport behavior.

Risks:
- Cache management uses a sentinel reclaim pointer (`TCP_METRICS_RECLAIM_PTR`), which is subtle and easy to misuse.
- Global hash mutation lock can become a scalability hotspot.
- Cached transport state can become stale or misleading; timeout refresh tries to mitigate that, but the correctness model is heuristic.

Study notes:
- Kernel stores RTT/RTTVAR internally in microseconds even though netlink preserves compatibility with legacy millisecond-style fields.
- Focus on `tcp_update_metrics()` and `tcp_init_metrics()` first; the netlink code is mostly inspection/deletion plumbing.
