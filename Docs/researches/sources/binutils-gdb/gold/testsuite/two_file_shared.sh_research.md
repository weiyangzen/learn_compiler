# Research: sources/binutils-gdb/gold/testsuite/two_file_shared.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/two_file_shared.sh`
- Purpose: checks debug-info address operations in a shared-library/two-file scenario are not left as zero.
- Deps/role: greps DWARF dump for `DW_OP_addr: 0`. Risk/study: negative oracle over debug info, not runtime behavior.
