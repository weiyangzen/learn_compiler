# Research: sources/bpf-next/drivers/android/binder/rust_binder_events.h

Source group: `group-001039-a4ed9cd15987`
Grouped report: `Docs/researches/groups/group-001039-a4ed9cd15987_research.md`

## `sources/bpf-next/drivers/android/binder/rust_binder_events.h`
- Purpose: declares tracepoint schema for Binder ioctl, wait, transaction, fd-transfer, command, and return events.
- Important symbols: `TRACE_EVENT(binder_ioctl)`, event class `binder_function_return_class`, `binder_wait_for_work`, `binder_transaction`, `binder_transaction_received`, `binder_transaction_fd_send/recv`, `binder_command`, `binder_return`.
- Dependencies: uses helpers from `rust_binder.h` to peel fields out of opaque Rust transaction/process/node pointers.
- Integration role: gives C trace infrastructure visibility into Rust Binder activity without requiring direct Rust trace definitions.
- Risks: same layout-coupling risk as `rust_binder.h`; `binder_transaction` assumes accessors return coherent objects and thread pointer may be null.
- Study notes: `_IOC_NR` indexing into the string tables is what ties trace printing to the command/return arrays used again in `stats.rs`.
