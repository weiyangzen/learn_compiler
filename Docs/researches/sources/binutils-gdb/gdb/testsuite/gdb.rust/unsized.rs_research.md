# Research: sources/binutils-gdb/gdb/testsuite/gdb.rust/unsized.rs

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/unsized.rs`
Unsized-type test using `struct V<T: ?Sized>` and coercions from `Box<V<[u8;3]>>` to `Box<V<[u8]>>` and from boxed arrays to boxed slices. It is useful for studying fat-pointer metadata and DST layout in Rust debug info.
