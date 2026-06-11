# Research: sources/bpf-next/net/rxrpc/proc.c

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/proc.c`
- Purpose: `/proc/net/rxrpc` observability. It defines seq iterators and formatters for calls, connections, bundles, peers, locals, plus `rxrpc_stats_show()`/`rxrpc_stats_clear()` for counters.
- Integration/risk/study: depends on the namespace-owned lists/hash tables initialized in `net_ns.c` and on state/completion string tables. The iterators mix RCU, read locks, and ad hoc position encoding across hash buckets; `stats_clear()` zeroes some atomic arrays with `memset`, so readers should treat these proc stats as diagnostic rather than strongly synchronized telemetry.
