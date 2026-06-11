# Research: sources/bpf-next/block/kyber-iosched.c

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/kyber-iosched.c`
- Purpose: implements the Kyber blk-mq I/O scheduler, which throttles per-domain queue depth to hit latency targets.
- Important symbols: domain enums (`KYBER_READ/WRITE/DISCARD/OTHER`), `struct kyber_queue_data`, `struct kyber_hctx_data`, `kyber_timer_fn()`, `kyber_dispatch_request()`, `kyber_completed_request()`, `kyber_limit_depth()`.
- Configuration/observability: sysfs latency target attributes `read_lat_nsec` and `write_lat_nsec`; extensive debugfs exposure under `CONFIG_BLK_DEBUG_FS`; tracepoints from `trace/events/kyber.h`.
- Dependencies: blk-mq scheduler hooks, `sbitmap_queue` token pools, per-CPU latency histograms, timers, request merge helpers, hardware-queue context mapping.
- Integration role: attaches as elevator `"kyber"` and manages dispatch fairness/batching by request domain while feeding back total and device I/O latency percentiles.
- Risks/study notes: dispatch depends on token acquisition and wait-queue wakeups; request lists exist both per-context and per-hctx; only read/write/discard domains contribute latency feedback; batching and domain switching logic is easy to misread without tracing.
