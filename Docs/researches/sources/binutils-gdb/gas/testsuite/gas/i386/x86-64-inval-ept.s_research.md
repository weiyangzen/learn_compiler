# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-ept.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-ept.s`
Purpose: negative tests for EPT-related instructions in 64-bit mode. Important items: `invept`/`invvpid` with wrong register classes, swapped operand order, and non-memory second operands in both syntaxes. Integration role: operand typing and instruction-form rejection. Risks/study notes: distinguishes “instruction exists” from “this specific encoding form exists”.
