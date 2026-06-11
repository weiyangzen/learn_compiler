# Research: sources/binutils-gdb/gas/testsuite/gas/i386/lock-1.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/lock-1.s`
Purpose: positive lock-prefix matrix for lockable instructions in both syntaxes. Important symbols/config: label `foo`, lockable ops including arithmetic/bit-test/RMW/`cmpxchg8b`; integration role: validates prefix legality and memory-operand enforcement for `lock`; risks/study notes: `xchg` is included because it is implicitly atomic but still accepted with `lock` in GAS.
