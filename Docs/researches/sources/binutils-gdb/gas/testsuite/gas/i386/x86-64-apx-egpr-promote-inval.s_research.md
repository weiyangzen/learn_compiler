# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-egpr-promote-inval.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-egpr-promote-inval.s`
Negative tests for EVEX-promoted/APX-enabled instructions when the underlying feature is disabled (`movbe`, `ept`, `kmov*`, `bmi/bmi2`) plus some VEX insert/extract/broadcast cases; role is ensuring promotion does not bypass feature checks; risk is arch-state leakage.
