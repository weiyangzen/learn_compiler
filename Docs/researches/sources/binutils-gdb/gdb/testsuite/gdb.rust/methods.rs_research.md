# Research: sources/binutils-gdb/gdb/testsuite/gdb.rust/methods.rs

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/methods.rs`
Dense Rust methods/traits test featuring trait `Whatever`, `HasMethods` with `repr(C)` and `extern "C" fn take`, plus enums with value/mut/take methods. Comments explicitly explain ABI motivation on i686, so this file is especially useful for studying debugger inferior calls, method resolution, and enum method dispatch.
