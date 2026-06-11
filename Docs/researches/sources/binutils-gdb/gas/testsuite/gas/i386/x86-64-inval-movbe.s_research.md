# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-movbe.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-movbe.s`
Purpose: negative coverage for illegal `movbe` register/memory width combinations. Important items: bad byte forms, reg-reg forms, and mismatched 16/32/64-bit operands in AT&T and Intel syntax. Integration role: MOVBE operand/form checker. Risks/study notes: contrast with `x86-64-movbe.s` to see the accepted width matrix.
