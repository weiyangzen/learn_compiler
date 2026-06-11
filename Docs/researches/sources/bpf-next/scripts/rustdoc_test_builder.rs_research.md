# Research: sources/bpf-next/scripts/rustdoc_test_builder.rs

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/rustdoc_test_builder.rs`
Post-processes `rustdoc`-generated doctest source from stdin, rewrites some generated code patterns, derives a shorter/stabler test name, and writes the result under `rust/test/doctests/kernel/`. Important behavior is extraction of the generated inner function name, qualification of `Result`, replacement of generated `unwrap()` with `assert!(is_ok())`, and file naming based on `_rust_kernel_`; risk is high coupling to exact `rustdoc` output syntax, which the file explicitly acknowledges as a hack.
