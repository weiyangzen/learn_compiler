# Research: sources/bpf-next/kernel/kcsan/report.c

Source group: `group-003917-7801e779d009`
Grouped report: `Docs/researches/groups/group-003917-7801e779d009_research.md`

## `sources/bpf-next/kernel/kcsan/report.c`
- Purpose: race report assembly, deduplication/rate-limiting, stack sanitization, and synchronized printk emission for KCSAN.
- Important symbols/configuration: `struct access_info`, `struct other_info`, `other_infos[]`, `report_times[]`, `report_lock`; filtering helpers `skip_report()` and `rate_limit_report()`; producer/consumer handoff `kcsan_report_set_info()` and `kcsan_report_known_origin()`; fallback `kcsan_report_unknown_origin()`.
- Dependencies: stacktrace capture/printing, kallsyms symbol resolution, debugfs filter hook `kcsan_skip_report_debugfs()`, lockdep and IRQ-trace helpers, watchpoint encoding helpers for false-positive filtering.
- Integration role: converts raw “watchpoint hit” events from `core.c` into human-readable, rate-limited diagnostics.
- Risks: reporting is serialized under a raw spinlock and even temporarily disables lockdep. Producer/consumer coordination depends on per-watchpoint `other_infos[]` slots and on the convention that size `0` means invalid. Verbose reporting can stall the producer thread briefly.
- Study notes: report dedup keys off top stack frames, not raw addresses alone. The code also repairs stack traces for reordered/scoped accesses by replacing frames with the stored access IP.
