# Research: sources/binutils-gdb/gas/testsuite/gas/i386/reg.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/reg.s`
Checks shift-by-immediate forms on `mm`/`xmm` destinations in both syntaxes, ending with `.p2align 4,0`; `_start` and the syntax switch are the main structure; role is one-register-operand parsing plus disassembly stability; risk is mixing MMX/SSE opcode families or Intel operand order.
