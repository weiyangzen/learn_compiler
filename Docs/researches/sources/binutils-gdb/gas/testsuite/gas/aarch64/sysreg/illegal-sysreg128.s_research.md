# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/illegal-sysreg128.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/illegal-sysreg128.s`
Negative D128 sysreg test for `mrrs/msrr`, checking disallowed 128-bit access to `accdata_el1` and invalid register classes/counts for `ttbr0_el1`. This depends on the special 128-bit sysreg access parser and register-pair validation.
