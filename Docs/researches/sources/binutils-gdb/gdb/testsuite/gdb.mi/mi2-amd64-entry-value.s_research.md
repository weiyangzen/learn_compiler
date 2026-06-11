# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi2-amd64-entry-value.s

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi2-amd64-entry-value.s`
Hand-kept/generated assembly companion to the previous C file, preserving optimized code plus DWARF and GNU call-site metadata. Important content is the emitted `DW_TAG_GNU_call_site`, `DW_AT_GNU_call_site_value`, `DW_OP_GNU_entry_value`, location lists like `.LLST5`, and symbolized break labels matching the C source. It depends on AMD64 codegen conventions and specific DWARF encodings, so it plays an ABI/debug-info regression role rather than business logic. Risk is brittleness: any compiler/codegen drift can invalidate exact line, register, or DWARF expectations.
