# Research: sources/binutils-gdb/gdb/testsuite/gdb.rust/unsized2.rs

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/unsized2.rs`
More advanced unsized-struct test with `MaybeUnsizedStruct<T: ?Sized>` and nested unsized coercions, including a final-field-only unsized struct variant. `main` keeps both sized and unsized references live, making it good for inspecting metadata-bearing references and nested DST composition.
