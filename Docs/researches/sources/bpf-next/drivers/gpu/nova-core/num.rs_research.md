# Research: sources/bpf-next/drivers/gpu/nova-core/num.rs

Source group: `group-001850-3d57c64145e0`
Grouped report: `Docs/researches/groups/group-001850-3d57c64145e0_research.md`

## `sources/bpf-next/drivers/gpu/nova-core/num.rs`
Utility layer for lossless numeric casts and bounded enums. It provides `impl_safe_as!`, `impl_const_into!`, `FromSafeCast`, `IntoSafeCast`, and the `bounded_enum!` macro so Nova code can avoid raw `as` casts where truncation would be easy to miss.

Dependencies are kernel build/static asserts and architecture config gates. Integration role is low-level infrastructure used by register and sequencer code; the main study point is that only explicitly enumerated conversions exist, so missing impl coverage is intentional rather than automatic.
