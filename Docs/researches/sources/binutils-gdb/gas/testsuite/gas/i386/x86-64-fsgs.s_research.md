# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-fsgs.s

Source group: `group-000248-f0bb10fe5b0e`
Grouped report: `Docs/researches/groups/group-000248-f0bb10fe5b0e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-fsgs.s`
Purpose: test FSGSBASE instruction support for 32-bit and 64-bit general registers in 64-bit mode.

Important symbols/configuration: `.text`, label `foo`, AT&T then Intel syntax. It covers `rdfsbase`, `rdgsbase`, `wrfsbase`, `wrgsbase` with low and extended registers (`ebx/rbx/r8d/r8`). It also includes `data16 rdfsbase %ecx`, a standalone `repe`, and raw `.insn 0x0fae/3, %cx`.

Dependencies: depends on FSGSBASE mnemonic support, operand-size prefix handling, extended-register encoding, and low-level `.insn` parsing.

Integration role: both a high-level mnemonic test and a low-level escape hatch test around the same opcode space.

Risks: the `repe` line and raw `.insn` are easy to misread; they likely target prefix/opcode corner cases, but the intended expected behavior is not visible here. No negative checks for illegal operand sizes are shown.

Study notes: the mixed use of named mnemonics and `.insn` suggests historical parser ambiguity or a need to verify exact prefix treatment.
