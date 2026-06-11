# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-rex2.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-rex2.s`
Core REX2 coverage showing effects of M/R4/X4/B4/W and older R3/X3/B3 bits using registers up to `r31`, SIB cases, and explicit legacy `rex.*` prefixes; role is validating the extended-register encoding substrate APX depends on; risk is any bitfield mapping bug cascading into many other tests.
