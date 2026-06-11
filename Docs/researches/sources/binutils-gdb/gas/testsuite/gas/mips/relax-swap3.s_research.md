# Research: sources/binutils-gdb/gas/testsuite/gas/mips/relax-swap3.s

Source group: `group-000261-ba8496208b12`
Grouped report: `Docs/researches/groups/group-000261-ba8496208b12_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/relax-swap3.s`
Negative-ish swap test around relaxed macros: `foo` uses `la` before `jr` and `beqz` plus `.insn` to ensure branch swapping is not attempted when the previous instruction is itself a relaxable macro; this targets scheduler conservatism.
