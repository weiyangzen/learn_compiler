# Research: sources/binutils-gdb/sim/testsuite/bpf/jmp32.s

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/bpf/jmp32.s`
Same branch matrix as `jmp.s`, but validating 32-bit comparison behavior (`jeq32`, `jgt32`, etc.). This matters because 32-bit signedness and truncation can diverge from 64-bit behavior even with identical numeric literals.
