# Research: sources/bpf-next/kernel/trace/trace_snapshot.c

Source group: `group-003952-9395ffe07c9f`
Grouped report: `Docs/researches/groups/group-003952-9395ffe07c9f_research.md`

## `sources/bpf-next/kernel/trace/trace_snapshot.c`
Purpose: snapshot-buffer management for ftrace instances, including boot-time allocation flags, conditional snapshots, tracefs control files, max-latency buffer swapping, mmap exclusion, and ftrace “snapshot” trigger commands.

Important symbols/configuration: boot params `alloc_snapshot` and `ftrace_boot_snapshot`; `tracing_snapshot_instance[_cond]()` trigger buffer capture; `tracing_alloc_snapshot_instance()`, `free_snapshot()`, `tracing_arm_snapshot[_locked]()`, and `tracing_disarm_snapshot()` manage allocation/arming; `update_max_tr()` / `update_max_tr_single()` swap live and snapshot buffers; `snapshot_fops` and `snapshot_raw_fops` expose snapshot tracefs interfaces; `CONFIG_DYNAMIC_FTRACE` adds per-function snapshot probes.

Dependencies/integration: tightly coupled to `trace_array`, main/snapshot `array_buffer`s, ring-buffer resize/swap APIs, tracer callbacks, tracefs, fsnotify, and ftrace probe command registration.

Risks: snapshot state is concurrency-sensitive. `tr->mapped`, `tr->snapshot`, and `tr->cond_snapshot` coordinate mmap, manual snapshot, and conditional snapshot paths; misuse returns `-EBUSY`. Some operations require IRQs disabled and hold `tr->max_lock`. Boot-allocation selection logic is string-list based and easy to misread.

Study notes: distinguish three concepts: allocation of snapshot storage, arming permission to swap, and actual swap/update. Conditional snapshot support piggybacks on the same max-trace buffer.
