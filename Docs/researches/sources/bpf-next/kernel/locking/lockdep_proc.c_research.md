# Research: sources/bpf-next/kernel/locking/lockdep_proc.c

Source group: `group-003920-692d805656d2`
Grouped report: `Docs/researches/groups/group-003920-692d805656d2_research.md`

## `sources/bpf-next/kernel/locking/lockdep_proc.c`
- Purpose: exposes lockdep state through `/proc/lockdep`, `/proc/lockdep_chains`, `/proc/lockdep_stats`, and `/proc/lock_stat`.
- Important symbols: `iterate_lock_classes()` scans `lock_classes[]` by bitmap/index instead of walking lists, explicitly avoiding races with `free_lock_classes` / zapped lists. `lockdep_ops`, `lockdep_chains_ops`, `lockstat_ops`, and `lock_stat_proc_ops` wire seq/proc interfaces.
- `/proc/lockdep`: `l_show()` prints each active class key, per-class op count, forward/backward dependency counts, usage chars, lock name, and direct `distance == 1` outgoing edges.
- `/proc/lockdep_chains`: gated by `CONFIG_PROVE_LOCKING`; `lc_show()` prints each cached dependency chain with IRQ-context labeling and the classes in the chain using `lock_chain_get_class()`.
- `/proc/lockdep_stats`: `lockdep_stats_show()` aggregates class usage categories, dependency counts, chain/block usage, stack-trace counts, max depths, zapped-class stats, and optional debug counters from `lockdep_stats_debug_show()`.
- `/proc/lock_stat`: gated by `CONFIG_LOCK_STAT`; it snapshots all active classes into a vmalloc’d `lock_stat_seq`, fills per-class `lock_class_stats` via `lock_stats()`, sorts by contention count, and prints wait/hold timing plus contention/contending callsites. Writing `'0'` clears accumulated stats with `clear_lock_stats()`.
- Risks/study notes: this file intentionally reads lockdep structures mostly without taking the graph lock, so it relies on bitmap/index iteration and RCU-safe field access patterns. The `lock_stat` path copies data before sorting/printing, reducing live-structure exposure.
