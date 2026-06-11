# Research: sources/bpf-next/rust/kernel/build_assert.rs

Source group: `group-004162-3c6c4ffe1447`
Grouped report: `Docs/researches/groups/group-004162-3c6c4ffe1447_research.md`

## `sources/bpf-next/rust/kernel/build_assert.rs`
Purpose: central build-time assertion API: `static_assert!`, `const_assert!`, `build_assert!`, and `build_error!`.
Important symbols: re-exports, the three macro levels, and detailed documentation about when each is appropriate.
Dependencies/integration: widely reused by other files here (`bits.rs`, `cpufreq.rs`) to enforce compile-time invariants that may depend on generics or values.
Risks/study notes: `build_assert!` is the least robust and may fail via optimizer/linker behavior if the compiler cannot prove the bad path unreachable; prefer `static_assert!` or `const_assert!` when possible.
