# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal-lse.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal-lse.s`
Macro-generated negative corpus for LSE atomics (`cas`, `swp`, `ld*`, `st*`, `casp`, etc.), stressing bad width combinations, wrong base register class, and illegal suffix/register arrangements. It is important because LSE families have many similar mnemonics with subtly different operand rules.
