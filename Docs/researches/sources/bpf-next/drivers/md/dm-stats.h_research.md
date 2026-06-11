# Research: sources/bpf-next/drivers/md/dm-stats.h

Source group: `group-002082-3a4c0c2c6b99`
Grouped report: `Docs/researches/groups/group-002082-3a4c0c2c6b99_research.md`

## `sources/bpf-next/drivers/md/dm-stats.h`
- Purpose: public internal interface for the DM statistics subsystem.
- Important symbols: `struct dm_stats` stores region list, mutex, per-CPU last-position cache, and `precise_timestamps` mode. `struct dm_stats_aux` carries per-I/O merge info and optional nanosecond start/duration.
- API surface: init/cleanup, message dispatcher, and hot-path accounting entry `dm_stats_account_io()`.
- Inline helpers: `dm_stats_used()` is a cheap list emptiness test; `dm_stats_record_start()` stamps `duration_ns` only when precise timing is enabled.
- Dependencies/integration: included by request-path code (`dm-rq.c`) and likely DM core for bio-based accounting.
- Study notes: header is intentionally small; most semantics live in `dm-stats.c`.
