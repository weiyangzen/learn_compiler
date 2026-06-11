# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-pushsection-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-pushsection-1.s`
Purpose: SCFI testcase for `.pushsection` creating a separate function/FDE while preserving the outer function state. Symbols/config: `foo` in `.text`, nested `foo2` in `.text2` with its own `.cfi_startproc`, then outer epilogue resumes. Dependencies/integration: function boundary tracking across pushed sections. Risks/study: very important for assembler state isolation.
