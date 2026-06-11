# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-asm-marker-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-asm-marker-1.s`
Purpose: SCFI testcase for hot/cold function splitting across sections with multiple `.cfi_startproc` blocks. Symbols/config: `foo` in `.text`, `foo.cold` in `.text.unlikely`, size directives placed after section switches. Dependencies/integration: SCFI/FDE generation must respect function/section boundaries. Risks/study: important for real-world compiler-emitted split functions.
