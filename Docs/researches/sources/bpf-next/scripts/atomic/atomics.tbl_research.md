# Research: sources/bpf-next/scripts/atomic/atomics.tbl

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/atomic/atomics.tbl`
- Purpose: declarative spec for atomic operation families to generate across `atomic_t`, `atomic64_t`, and `atomic_long_t`.
- Important configuration: columns are `name`, `meta`, `args...`; meta letters encode return type and memory-order variant generation (`B/b/v/I/R/F/l/s`); args encode pointer/base/const-pointer parameter kinds.
- Dependencies/integration: consumed by `gen-atomic-fallback.sh`, `gen-atomic-instrumented.sh`, `gen-atomic-long.sh`, and `gen-rust-atomic-helpers.sh`.
- Risks/study notes: small table, large blast radius. Adding or changing one row affects multiple generated headers and Rust helper glue. Study alongside `atomic-tbl.sh` to decode `fetch_`, `_return`, acquire/release/relaxed expansion.
