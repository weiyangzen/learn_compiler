# Research: sources/bpf-next/rust/kernel/impl_flags.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/impl_flags.rs`
- Purpose: macro generator for strongly typed bitflag mask structs plus single-flag enums.
- Important symbols: `impl_flags!` expands a transparent mask type, a repr-backed enum, conversion impls, bitwise operators, and helpers like `empty`, `all_bits`, `contains`, `contains_any`, `contains_all`.
- Dependencies/integration: reused by modules such as the GPU buddy allocator to avoid handwritten flag boilerplate.
- Risks/study notes: `Not` and `BitXor` are masked with `all_bits()` so only declared flags survive; it assumes the provided enum values form the complete valid bit universe.
