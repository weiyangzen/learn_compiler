# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/dis-partial-insn.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/dis-partial-insn.s`
Purpose: partial-instruction disassembly test. With `norvc` and a single `nop`, it likely pairs with truncated object extraction elsewhere to ensure incomplete trailing bytes are handled cleanly. Study note: the source itself is intentionally minimal; the interesting behavior is downstream disassembly of partial text.
