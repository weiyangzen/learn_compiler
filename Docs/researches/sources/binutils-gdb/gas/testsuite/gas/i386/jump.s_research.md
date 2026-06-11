# Research: sources/binutils-gdb/gas/testsuite/gas/i386/jump.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/jump.s`
Purpose: control-transfer syntax test for near/far `jmp`/`call` in AT&T and Intel syntaxes. Important symbols/config: externs `xxx`/`yyy`, local label `1`, far forms like `ljmp`, `lcall`, `seg:offset` Intel notation; integration role: validates operand parsing, indirection, and far-pointer syntax in 32-bit mode; risks/study notes: especially useful for comparing GAS’s Intel far-jump notation acceptance against AT&T forms.
