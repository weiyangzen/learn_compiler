# Research: sources/bpf-next/net/ipv4/metrics.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/metrics.c`
- Purpose: parses IPv4 route metrics netlink attributes into internal `dst_metrics`.
- Important symbols: `ip_metrics_convert()` validates/normalizes `RTAX_*` attributes, resolves congestion-control names via `tcp_ca_get_key_by_name()`, clamps MTU/MSS/hoplimit, and sets `DST_FEATURE_ECN_CA` when needed; `ip_fib_metrics_init()` returns either shared defaults or a refcounted allocated metrics block.
- Dependencies: rtnetlink metric attribute layout, TCP congestion-control registry, `dst_default_metrics`, and extack for precise error reporting.
- Integration role: likely used during IPv4 FIB route insertion/update paths to convert netlink `RTA_METRICS` into the stored per-route metrics object.
- Risks: correctness depends on `RTAX_*` numbering and array indexing (`metrics[type - 1]`); semantic validation for `RTAX_CC_ALGO` is delegated to TCP CA lookup, so unsupported algorithms fail route creation.
- Study notes: this is a narrow translation layer, not a metrics consumer.
