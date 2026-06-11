# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/arc/double_regs.s

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/arc/double_regs.s`
Purpose: ARC disassembly testcase for a raw encoded instruction involving double registers. It injects bytes directly rather than using mnemonic syntax.

Important symbols/configuration: `.cpu HS`, `.text`, one `.byte` sequence `0x9e,0x2f,0x20,0x75`. This avoids assembler-side validation and tests decoder output.

Integration role: checks ARC disassembler recognition/formatting of double-register encodings on HS cores. Raw bytes keep the test focused on decode, not assemble.

Risks/study notes: meaning depends on decoder tables external to this file; comments are absent, so study needs expected-output companion files.
