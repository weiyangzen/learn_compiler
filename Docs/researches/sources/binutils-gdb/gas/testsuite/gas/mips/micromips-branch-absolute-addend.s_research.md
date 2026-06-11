# Research: sources/binutils-gdb/gas/testsuite/gas/mips/micromips-branch-absolute-addend.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/micromips-branch-absolute-addend.s`
Purpose: absolute-target microMIPS branch test where the branch destination is `bar + 0x1234` and `bar` is an absolute `.set` symbol. Important configuration is `.set micromips` inside a normal function shell; risk is absolute-address branch rewriting and addend handling for compact branch forms.
