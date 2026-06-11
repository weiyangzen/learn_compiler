# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal-sysp-tlbip-optional.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal-sysp-tlbip-optional.s`
Focused negative test for system instruction parsing under `.arch armv9.4-a+d128`; it checks `tlbip vale3nxs` is rejected when no explicit GPR is present. The inline comment is the key study note: this exercises the `F_HASXT` rule that forbids silently using `xzr`.
