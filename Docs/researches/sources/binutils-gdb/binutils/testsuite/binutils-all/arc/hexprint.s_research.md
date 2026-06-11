# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/arc/hexprint.s

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/arc/hexprint.s`
Purpose: tiny ARC testcase likely focused on formatting negative immediates in printed output. It contains a store with displacement `-9`.

Important symbols/configuration: `.cpu EM`, `st r0,[r1,-9]`. The mnemonic itself is ordinary; the operand rendering is the point.

Integration role: useful for assembler/disassembler pretty-print consistency, especially sign/hex display rules. The filename suggests output-format verification more than semantic validation.

Risks/study notes: single-instruction edge case; easy to overlook but good at catching formatting regressions.
