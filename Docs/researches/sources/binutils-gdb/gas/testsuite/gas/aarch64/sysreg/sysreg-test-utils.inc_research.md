# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg-test-utils.inc

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg-test-utils.inc`
Shared macro include defining `rw_sys_reg` and `rw_sys_reg_128`, the core helpers used throughout the sysreg tests. It is a small but central dependency: many files rely on its `r=`/`w=` booleans to express expected access rights succinctly.
