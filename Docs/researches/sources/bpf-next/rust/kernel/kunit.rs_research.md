# Research: sources/bpf-next/rust/kernel/kunit.rs

Source group: `group-004165-c26eaf83af98`
Grouped report: `Docs/researches/groups/group-004165-c26eaf83af98_research.md`

## `sources/bpf-next/rust/kernel/kunit.rs`
- Purpose: KUnit-facing Rust test support: printk-backed logging, assertion macros (`kunit_assert!`, `kunit_assert_eq!`), suite/case builders, and `in_kunit_test()`.
- Important symbols/config: `err`/`info` are `CONFIG_PRINTK`-gated; `kunit_assert!` synthesizes static `kunit_loc`/`kunit_unary_assert` records and calls `__kunit_do_failed_assertion` plus `__kunit_abort`; `kunit_unsafe_test_suite!` emits linker-section registration data.
- Dependencies/integration: depends on low-level `bindings` for KUnit and printk, `CStr` helpers, and proc-macro-generated test code (`#[kunit_tests(...)]`); this is the Rust-side ABI glue that lets generated Rust tests look like native KUnit suites.
- Risks/study notes: failed assertions abort through C without Rust unwinding/destructor execution, and the file explicitly documents UB-adjacent concerns around foreign unwind behavior; `kunit_assert_eq!` currently degrades to a boolean equality check instead of type-specific binary assertion formatting.
