# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/brbe-invalid.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/brbe-invalid.s`
Bulk negative sysreg test asserting BRBE source/target/info banks are read-only by attempting `msr` to all of them. Integration is sysreg access-permission coverage; risk is long-list maintenance if the architectural register set changes.
