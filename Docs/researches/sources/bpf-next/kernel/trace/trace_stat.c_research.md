# Research: sources/bpf-next/kernel/trace/trace_stat.c

Source group: `group-003952-9395ffe07c9f`
Grouped report: `Docs/researches/groups/group-003952-9395ffe07c9f_research.md`

## `sources/bpf-next/kernel/trace/trace_stat.c`
Purpose: generic infrastructure for one-shot tracer statistics exported as tracefs files, with per-open snapshotting/sorting into an rbtree for stable output order.

Important symbols/configuration: `struct stat_session` ties a `tracer_stat` provider to a tracefs file and a sorted `rb_root`; `stat_seq_init()` rebuilds the tree on each open; `insert_stat()` orders nodes by `tracer_stat.stat_cmp` or `dummy_cmp`; `register_stat_tracer()` / `unregister_stat_tracer()` manage lifecycle under `all_stat_sessions_mutex`.

Dependencies/integration: depends on `trace_stat.h` callback contract, tracefs, seq_file, rbtree, and tracing dentry initialization. Providers supply iteration, comparison, show, and optional release/header callbacks.

Risks: every file open rebuilds and duplicates stat entries, so provider callbacks must allocate/release correctly. No deduplication is enforced; ordering entirely depends on `stat_cmp`. Session destruction removes tracefs then frees all cached stats.

Study notes: the design is intentionally snapshot-per-open, not live iteration over tracer-owned data. That simplifies readers at the cost of open-time work.
