# Research: sources/binutils-gdb/gdb/testsuite/gdb.dap/rust-slices.rs

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dap/rust-slices.rs`
Purpose: Rust DAP fixture for arrays, slices, and string slices. `main` creates `array`, `slice = &array[1..2]`, and `hello = "hello"` before `STOP`; compiler warnings are suppressed with crate-level `allow` attributes. Study note: this isolates Rust fat-pointer/slice presentation.
