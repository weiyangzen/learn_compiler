# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/codeview1.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/codeview1.s`
Main source for a CodeView/include test: defines `main`, emits `nop`, includes `codeview2.s`, then emits another `nop`. Its purpose is to verify debug/line mapping through `.include`, with risk centered on source-file attribution rather than instruction encoding.
