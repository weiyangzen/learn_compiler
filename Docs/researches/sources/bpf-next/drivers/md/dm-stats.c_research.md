# Research: sources/bpf-next/drivers/md/dm-stats.c

Source group: `group-002082-3a4c0c2c6b99`
Grouped report: `Docs/researches/groups/group-002082-3a4c0c2c6b99_research.md`

## `sources/bpf-next/drivers/md/dm-stats.c`
- Purpose: per-region DM I/O statistics subsystem with optional precise timestamps and latency histograms, exposed via DM message commands.
- Important symbols: `struct dm_stat` describes one stats region set; `struct dm_stat_shared` holds in-flight counters and temporary aggregation buffers; `struct dm_stat_percpu` stores per-CPU counters/histograms. `shared_memory_amount` globally caps memory usage.
- Memory model: allocations use `dm_kvzalloc()`/`dm_kvfree()` with explicit shared-memory accounting to prevent user-triggered overconsumption. Cleanup may use `call_rcu`, `synchronize_rcu_expedited`, or `rcu_barrier` depending on vmalloc/RCU constraints.
- Data path integration: `dm_stats_account_io()` records start/end events, merge detection, jiffies or nanosecond durations, in-flight queue time, and histogram buckets. Fast path iterates active regions under RCU.
- Control plane: `dm_stats_message()` dispatches `@stats_create`, `@stats_delete`, `@stats_clear`, `@stats_list`, `@stats_print`, `@stats_print_clear`, and `@stats_set_aux`. `message_stats_create()` parses ranges, step sizes, optional `precise_timestamps` and `histogram:` features.
- Dependencies/integration: used by core/request paths through `dm_stats_account_io()` and `dm_stats_record_start()`. Requires suspend/resume callbacks during region creation to guarantee an exact starting point.
- Risks/study notes: arithmetic overflow checks are extensive and central to safety; 32-bit accounting requires IRQ disabling for correctness; histogram parsing and print paths are user-controlled, so bounds logic matters.
