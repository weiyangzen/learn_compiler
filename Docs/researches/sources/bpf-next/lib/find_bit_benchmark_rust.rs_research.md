# Research: sources/bpf-next/lib/find_bit_benchmark_rust.rs

Source group: `group-003969-4b80db46995d`
Grouped report: `Docs/researches/groups/group-003969-4b80db46995d_research.md`

## `sources/bpf-next/lib/find_bit_benchmark_rust.rs`
- Purpose: Rust benchmark module for `BitmapVec::next_bit()` and `next_zero_bit()`.
- Important symbols/config: `Benchmark` module type, helpers `test_next_bit()` / `test_next_zero_bit()`, `find_bit_test()`, and `module!` metadata; uses `BITMAP_LEN` and `SPARSENESS` to mirror dense/sparse scenarios.
- Dependencies/integration: depends on kernel Rust allocation/time/bitmap APIs plus `bindings::__get_random_u32_below()` in a small `unsafe` block; module init returns `Err(code::EINVAL)` to permit repeated insertion.
- Risks/study notes: benchmark coverage is narrower than the C module, allocation failures panic via `expect`, and the explicit `if i == BITMAP_LEN { break; }` is there because hardened Rust bitmap bounds are strict.
