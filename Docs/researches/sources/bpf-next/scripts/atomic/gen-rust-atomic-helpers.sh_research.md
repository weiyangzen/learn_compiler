# Research: sources/bpf-next/scripts/atomic/gen-rust-atomic-helpers.sh

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/atomic/gen-rust-atomic-helpers.sh`
- Purpose: generates C helper wrappers exported to Rust for atomic and atomic64 operations.
- Important symbols: `gen_proto_order_variant()` emits `__rust_helper` functions named `rust_helper_<atomic op>` that forward directly to the C atomic API.
- Dependencies/integration: sources `atomic-tbl.sh`, consumes `atomics.tbl`, includes `linux/atomic.h`, and writes the generated C under `rust/helpers/atomic.c`.
- Risks/study notes: unlike the fallback generator, this script targets the public instrumented API names, not `raw_*`. It does not generate `atomic_long` helpers, only `atomic` and `atomic64`.
