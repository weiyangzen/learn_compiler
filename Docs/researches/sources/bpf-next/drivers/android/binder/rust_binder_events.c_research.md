# Research: sources/bpf-next/drivers/android/binder/rust_binder_events.c

Source group: `group-001039-a4ed9cd15987`
Grouped report: `Docs/researches/groups/group-001039-a4ed9cd15987_research.md`

## `sources/bpf-next/drivers/android/binder/rust_binder_events.c`
- Purpose: defines Binder command/return string tables and instantiates tracepoints.
- Important symbols: `binder_command_strings`, `binder_return_strings`, `CREATE_TRACE_POINTS`, `CREATE_RUST_TRACE_POINTS`.
- Dependencies: included by `stats.rs` via extern arrays for name lookup, and by trace headers/macros in `rust_binder_events.h`.
- Integration role: one of the C anchors for trace/log observability; also extends command/return name availability into Rust stats printing.
- Risks: arrays must stay aligned with ioctl numeric `_IOC_NR` values and with Rust count constants in `stats.rs`; missing newer commands would silently print `unknown`.
- Study notes: return strings include freeze-related values like `BR_FROZEN_REPLY`, `BR_ONEWAY_SPAM_SUSPECT`, and `BR_TRANSACTION_PENDING_FROZEN`.
