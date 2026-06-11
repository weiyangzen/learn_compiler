# Research: sources/binutils-gdb/gas/testsuite/gas/arc/dis-inv.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/dis-inv.s`
Purpose: disassembler/assembler support test for HS invalidation/locking ops. Important symbols/config: `.cpu HS`, `llockd`, `scondd`. Dependencies: HS opcode table and objdump round-trip. Integration role: verifies newer synchronization mnemonics print/assemble correctly. Risks/study: no control-flow context; purely mnemonic coverage.
