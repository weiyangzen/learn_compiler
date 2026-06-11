# Research: sources/bpf-next/rust/kernel/io/poll.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/io/poll.rs`
- Purpose: polling helpers for repeatedly reading hardware state until ready, error, or timeout/retry exhaustion.
- Important symbols: `read_poll_timeout`, `read_poll_timeout_atomic`.
- Dependencies/integration: uses `Delta`, `Instant<Monotonic>`, `fsleep`/`udelay`, `cpu_relax`, and `might_sleep`.
- Risks/study notes: nonatomic version always calls `might_sleep`; both helpers return the last successful value only when `cond` matches, otherwise `ETIMEDOUT`; callers supply the actual I/O closure, so error propagation is direct and unmodified.
