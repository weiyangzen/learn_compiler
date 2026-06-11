# Research: sources/binutils-gdb/gdb/testsuite/gdb.rust/pp.py

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/pp.py`
Python pretty-printer for Rust test `pp.rs`, appending `lookup_function` to `gdb.pretty_printers` and formatting `pp::Inner` as `x(<value>)`. Integration is direct and simple; risk is reliance on exact Rust-generated type tag spelling.
