# Research: sources/binutils-gdb/gold/testsuite/thumb_bl_in_range.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/thumb_bl_in_range.s`
- Purpose: ARM/Thumb fixture placing backward and forward `bl` targets just within branch range.
- Symbols/config: `_backward_target`, `_forward_target`, `_backward_test`, `_forward_test`, `_start`, padding via `.space`. Integration: lets linker prove no stubs are needed. Risk/study: exact padding/alignment is critical; comment typo in `.type` label name is benign if assembler ignores symbol-name string mismatch.
