# Research: sources/binutils-gdb/gas/testsuite/gas/i386/user_msr-inval.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/user_msr-inval.s`
Negative test for illegal 32-bit `urdmsr`/`uwrmsr` using 64-bit extended registers; role is rejecting unsupported USER_MSR forms in 32-bit mode; risk is feature or mode gating being bypassed.
