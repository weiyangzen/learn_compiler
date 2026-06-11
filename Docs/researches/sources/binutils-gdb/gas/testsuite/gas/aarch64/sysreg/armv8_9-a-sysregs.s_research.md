# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/armv8_9-a-sysregs.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/armv8_9-a-sysregs.s`
Large Armv8.9-A sysreg corpus using `sysreg-test-utils.inc` macro `rw_sys_reg` to cover many new FEAT_* registers and `at` instructions. The important dependency is the include macro plus architecture feature tables; this file is broad integration coverage for sysreg name tables and access permissions.
