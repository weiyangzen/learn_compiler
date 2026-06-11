# Research: sources/binutils-gdb/gdb/testsuite/gdb.rust/fnfield.rs

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/fnfield.rs`
Exercises method-vs-field-name ambiguity: `Foo` has field `f: fn() -> i32` and methods `f(&self)`/`g(&self)`, and `main` calls both `foo.f()` and `(foo.f)()`. This is useful for expression parsing, member lookup, and callable-field inspection in Rust debug info.
