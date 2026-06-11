# Research: sources/bpf-next/rust/kernel/bits.rs

Source group: `group-004162-3c6c4ffe1447`
Grouped report: `Docs/researches/groups/group-004162-3c6c4ffe1447_research.md`

## `sources/bpf-next/rust/kernel/bits.rs`
Purpose: compile-time and runtime-safe bit-mask helpers matching `bits.h`, generated for `u64`, `u32`, `u16`, and `u8`.
Important symbols: `checked_bit_*` and `bit_*` from `impl_bit_fn!`, plus `genmask_checked_*` and `genmask_*` from `impl_genmask_fn!`; compile-time variants use `build_assert!` to reject invalid bit positions/ranges.
Dependencies/integration: depends on `build_assert` behavior and `macros::paste` for symbol generation; intended as small pure helpers usable across kernel Rust code.
Risks/study notes: checked variants return `Option`, compile-time variants intentionally fail the build for invalid constants. The mask formula `(high | (high - 1)) & !(low - 1)` is the key implementation detail worth remembering.
