# Research: sources/bpf-next/rust/macros/kunit.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/macros/kunit.rs`
Rewrites an inline Rust module into a KUnit suite by gating it on `CONFIG_KUNIT`, preserving non-test items, wrapping each `#[test]` function in a C ABI trampoline, and generating `TEST_CASES` plus `kunit_unsafe_test_suite!`. It depends on `syn`, `CString`, kernel KUnit bindings/macros, and `helpers::file()`; risks include strict inline-module-only support, hardcoded line `0` in generated assert macros, `static mut TEST_CASES`, and per-test behavior being shaped by generated wrappers rather than ordinary Rust test harness semantics.
