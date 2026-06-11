# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-lockbad-1.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-lockbad-1.s`
Purpose: negative companion for `lock` usage. Important items: `lock` on `mov`, reg-reg ALU, register-only unary ops, `xchg` reg-reg, and memory-as-source ALU forms in both syntaxes. Integration role: lock-prefix legality rejection. Risks/study notes: central rule is that lockable forms require a writable memory destination.
