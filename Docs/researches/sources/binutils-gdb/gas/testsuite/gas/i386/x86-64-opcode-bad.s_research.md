# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-opcode-bad.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-opcode-bad.s`
Purpose: rejects malformed `.insn` opcode constructions in x86-64. Important items: VEX `.insn` using `%k` and GPR combinations that should not match legal templates. Integration role: low-level opcode-template validation. Risks/study notes: value is in assembler internals rather than ISA surface syntax.
