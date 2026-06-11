# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-rep.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-inval-rep.s`
Purpose: rejects `rep`/`repe`/`repz`/`repne`/`repnz` prefixes on plain arithmetic. Important items: all variants applied to `add %rbx, %rax`. Integration role: prefix legality checker. Risks/study notes: intentionally tiny because the failure condition is prefix-class specific, not opcode-family wide.
