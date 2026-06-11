# Research: sources/bpf-next/scripts/rustdoc_test_gen.rs

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/rustdoc_test_gen.rs`
- Purpose: converts saved `rustdoc` doctest fragments under `rust/test/doctests/kernel` into two generated test artifacts: Rust KUnit wrappers (`rust/doctests_kernel_generated.rs`) and a C KUnit suite registration file (`rust/doctests_kernel_generated_kunit.c`).
- Important symbols: `find_real_path()` reconstructs original `rust/kernel/.../*.rs` source paths from rustdoc’s underscore-flattened filenames; `main()` sorts doctest files, groups by source file, assigns stable per-file sequence IDs, computes `body_offset`, and emits overridden `assert!`/`assert_eq!` macros that route to `::kernel::kunit_assert*!`.
- Dependencies/integration: relies on `srctree`, the prior doctest builder naming convention (`{file}_{line}_{number}`), kernel Rust KUnit helpers, and KUnit C macros. Output path names show it is part of the kernel Rust doctest build pipeline.
- Risks/study notes: path reconstruction panics on zero or multiple candidates, so file/directory naming ambiguities under `rust/kernel` are fatal. Line mapping depends on finding literal `fn main() {` and on anchor arithmetic staying aligned with emitted wrapper lines.
