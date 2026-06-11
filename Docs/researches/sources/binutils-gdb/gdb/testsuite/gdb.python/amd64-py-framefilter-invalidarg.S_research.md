# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/amd64-py-framefilter-invalidarg.S

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/amd64-py-framefilter-invalidarg.S`
Hand-patched assembly/DWARF testcase for Python frame-filter robustness against invalid argument locations. Key detail is the `argc` formal parameter’s `DW_AT_location` being replaced with `DW_OP_drop`, making it nonsensical, while the rest of the CU remains a normal `main(int,char**)`. Depends on AMD64 assembly and explicit DWARF editing. Study note: this is intentionally malformed debug info.
