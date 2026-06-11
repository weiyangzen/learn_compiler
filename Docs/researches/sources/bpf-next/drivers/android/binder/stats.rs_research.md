# Research: sources/bpf-next/drivers/android/binder/stats.rs

Source group: `group-001039-a4ed9cd15987`
Grouped report: `Docs/researches/groups/group-001039-a4ed9cd15987_research.md`

## `sources/bpf-next/drivers/android/binder/stats.rs`
- Purpose: lightweight per-command/per-return statistics collection for binder_logs.
- Important symbols: `GLOBAL_STATS`, `BinderStats`, `BC_COUNT`, `BR_COUNT`, `inc_bc`, `inc_br`, `debug_print`, and the `strings` module that imports C string tables.
- Dependencies: uses Binder command/return constants from `defs::*` and C arrays from `rust_binder_events.c`.
- Integration role: `BinderReturnWriter::write_code` and command paths elsewhere increment counters; seq_file dump routines in `rust_binder_main.rs` print them.
- Risks: count-array sizes depend on the highest `_IOC_NR` constants; any new command/return introduced without updating bounds or string arrays can produce missing stats labels.
- Study notes: counters are relaxed atomics only, so this is intentionally approximate telemetry rather than synchronized accounting.
