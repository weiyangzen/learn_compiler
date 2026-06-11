# Research: sources/bpf-next/tools/perf/scripts/python/netdev-times.py

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/scripts/python/netdev-times.py`
- Purpose: reconstructs RX/TX packet lifecycles across IRQ, softirq, NAPI, queue, xmit, free, and skb-copy tracepoints and prints timeline-style reports.
- Important symbols/config: global event buffers (`all_event_list`, `irq_dic`, `net_rx_dic`, `rx_skb_list`, `tx_queue_list`, `tx_xmit_list`, `tx_free_list`), `buffer_budget` overflow accounting, and CLI-like options parsed from `sys.argv` (`tx`, `rx`, `dev=`, `debug`).
- Dependencies/integration: consumes many perf tracepoint callbacks (`irq__*`, `napi__napi_poll`, `net__*`, `skb__*`) and relies on `Core`/`Util` helpers like `nsecs()` and `symbol_str()`.
- Risks/study notes: matching is mostly O(n) list scans by `skbaddr`; missing or reordered tracepoints can leave stale buffer state; the sort key uses `cmp_to_key(lambda a,b: a[EINFO_IDX_TIME] < b[EINFO_IDX_TIME])`, which is not a valid three-way comparator in Python and is a likely correctness bug.
