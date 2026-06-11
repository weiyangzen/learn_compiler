# Research: sources/bpf-next/net/core/gen_stats.c

Source group: `group-004048-0d449f8275ac`
Grouped report: `Docs/researches/groups/group-004048-0d449f8275ac_research.md`

## `sources/bpf-next/net/core/gen_stats.c`
Purpose: generic netlink stats marshaling and aggregation utilities for basic counters, queue stats, rate estimators, and app-specific xstats. Important symbols: `gnet_stats_start_copy[_compat]()` initializes a `gnet_dump`, optionally grabs a stats lock, and starts a top-level TLV; `gnet_stats_add_basic()` / `gnet_stats_read_basic()` aggregate plain or per-CPU `gnet_stats_basic_sync`; `gnet_stats_copy_basic[_hw]()`, `gnet_stats_copy_rate_est()`, `gnet_stats_copy_queue()`, and `gnet_stats_copy_app()` append typed TLVs and optionally fill backward-compatible `tc_stats`; `gnet_stats_finish_copy()` finalizes attribute lengths and emits compat/xstats payloads. Dependencies/config: built on netlink attribute helpers, `gen_estimator_read()`, qdisc-related stat types, per-CPU stat iteration, and optional caller-provided spinlock protection. Integration role: canonical serializer for traffic-control and other net-core stats consumers. Risks/study notes: failure paths unlock and clear compat buffers aggressively; 64-bit extensions are emitted only when 32-bit compat fields truncate; callers must honor context comments because some helpers are not IRQ/BH safe.
