# Research: sources/binutils-gdb/gas/testsuite/gas/i386/intelpic.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/intelpic.s`
Purpose: Intel-syntax PIC relocation/addressing test with `@GOTOFF`, `@GOT`, local labels, and computed jump tables. Important symbols/config: `gs_foo`, `bar`, `.LC0`, `.L11/.L12`, plain `L11/L12`; integration role: covers PIC expression parsing and label scoping in Intel mode; risks/study notes: the duplicated dotted and non-dotted labels are worth noting because they stress symbol lookup and local/global naming rules.
