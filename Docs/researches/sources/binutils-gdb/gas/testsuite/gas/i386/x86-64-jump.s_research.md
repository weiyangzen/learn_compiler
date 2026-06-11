# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-jump.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-jump.s`
Purpose: covers near/far `jmp`/`call` spellings, indirect forms, label expressions, and `jecxz/jrcxz` in both syntaxes. Important items: `ljmp/lcall` with memory, symbol-indirect `*xxx`, Intel `near ptr`/`far ptr`, and local relative forms like `$+2` and `.+2`. Integration role: control-transfer parser/encoder coverage. Risks/study notes: good compact map of GAS syntax diversity for x86-64 branching.
