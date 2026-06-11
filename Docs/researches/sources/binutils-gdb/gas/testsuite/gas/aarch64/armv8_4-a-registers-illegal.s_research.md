# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8_4-a-registers-illegal.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8_4-a-registers-illegal.s`
Negative sysreg/TLBI/PSTATE test for Armv8.4-A register additions, mostly by using `W` registers where `X` is required or by using bad TLBI operand forms. This file depends on precise operand-class checking in parser/sysreg tables and is important because these failures are easy to miss if register-width validation is too permissive.
