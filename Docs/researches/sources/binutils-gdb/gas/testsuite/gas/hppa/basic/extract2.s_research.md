# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/extract2.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/extract2.s`
Word-form extract coverage (`extrw,u` and `extrw,s`) with both fixed positions and `%sar`-selected positions. It helps verify the assembler distinguishes signed vs unsigned extraction and immediate vs `%sar` forms; risks remain lack of boundary field tests and no explicit encoding comments.
