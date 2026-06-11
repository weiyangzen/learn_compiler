# Research: sources/bpf-next/drivers/android/binder/rust_binder.h

Source group: `group-001039-a4ed9cd15987`
Grouped report: `Docs/researches/groups/group-001039-a4ed9cd15987_research.md`

## `sources/bpf-next/drivers/android/binder/rust_binder.h`
- Purpose: C-visible ABI bridge exposing Rust Binder object layouts and helper accessors for tracepoints or C-side helpers.
- Important symbols: opaque typedefs `rust_binder_transaction/process/node`; layout structs `rb_process_layout`, `rb_transaction_layout`, `rb_node_layout`, aggregated in `rust_binder_layout`; inline accessors like `rust_binder_transaction_debug_id`.
- Dependencies: depends on the Rust module exporting `RUST_BINDER_LAYOUT` and matching field offsets from Rust constants.
- Integration role: lets C trace/event code inspect selected Rust object fields without knowing Rust internals, using offset-based pointer arithmetic.
- Risks: extremely ABI-sensitive. Any Rust field reorder/layout change must update exported offsets or C accessors become memory-unsafe.
- Study notes: nullable handling exists only for `rust_binder_transaction_target_node`; other helpers assume valid non-null objects and correct arc offsets.
