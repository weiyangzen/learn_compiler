# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8-ras-1.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8-ras-1.s`
Architecture-gated positive test for RAS system instructions/registers across `.arch armv8-a+ras`, `armv8.1-a+ras`, and `armv8.2-a+ras`, using `rw_sys_reg` to generate `mrs`/`msr` as appropriate. It depends on architecture-extension enablement and sysreg tables, integrates as feature-gating coverage, and the main risk is spec churn in read/write permissions or register availability across architecture revisions.
