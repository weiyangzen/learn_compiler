# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8-ras-1_1-invalid.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8-ras-1_1-invalid.s`
Single negative test asserting that `erxpfgf_el1` is read-only by attempting `msr erxpfgf_el1, x0`. Integration role is permission-check coverage in the sysreg database; risk is low, but it is tightly coupled to architectural access metadata.
