# Research: sources/binutils-gdb/gdb/testsuite/gdb.rust/generics.rs

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/generics.rs`
Rust generic/inferior-call test using `#[repr(C)]` tuple struct `Hold<T>` and `extern "C"` generic `identity<T>` to coerce C-like calling conventions. `main` instantiates several monomorphizations and nested generic values, making it a compact study case for Rust generics in symbols and values.
