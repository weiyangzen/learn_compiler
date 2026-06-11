# Research: sources/binutils-gdb/gas/testsuite/gas/tic6x/unwind-1.s

Source group: `group-000269-a6c9f2100c62`
Grouped report: `Docs/researches/groups/group-000269-a6c9f2100c62_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic6x/unwind-1.s`
Purpose: positive C6x unwind-generation suite using `.cfi_sections .c6xabi.exidx`, multiple `.cfi_startproc/.cfi_endproc` regions, explicit `.personalityindex`, and varied stack layouts. Functions `f0`-`ff` cover standard, compact, frame-pointer, aligned/misaligned pair, and custom layouts. Integration role is assembler-side unwind opcode synthesis; risks are layout recognition, CFA tracking, and personality selection.
