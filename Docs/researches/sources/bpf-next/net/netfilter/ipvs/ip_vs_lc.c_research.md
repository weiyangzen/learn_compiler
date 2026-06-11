# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_lc.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_lc.c`
Provides the simplest least-connection scheduler `lc`: scan `svc->destinations` and choose the backend with minimal `ip_vs_dest_conn_overhead`, skipping overloaded or `weight == 0` (quiesced) destinations. Its only notable symbol is `ip_vs_lc_schedule`, registered via a minimal `ip_vs_scheduler`; dependencies are limited to IPVS core list iteration and destination counters. Integration role is baseline stateless scheduling with no per-service state. Study note: behavior is intentionally simple, so correctness depends almost entirely on what `ip_vs_dest_conn_overhead()` means in `ip_vs.h`.
