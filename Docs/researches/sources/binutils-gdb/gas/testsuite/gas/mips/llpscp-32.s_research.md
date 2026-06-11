# Research: sources/binutils-gdb/gas/testsuite/gas/mips/llpscp-32.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/llpscp-32.s`
Purpose: tests `llwp/scwp` operand parsing and macro expansion in 32-bit mode, including bare-register, immediate offset, `%lo(sync_mem)` and oversized constant forms. Key symbol is `sync_mem` in `.data`; risk is macro selection for pair-load/store atomic instructions and relocation handling when the address is symbolic.
