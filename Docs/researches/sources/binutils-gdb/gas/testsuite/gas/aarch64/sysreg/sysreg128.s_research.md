# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg128.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/sysreg128.s`
Positive 128-bit sysreg access file under `.arch armv9.4-a+d128+the`, using `rw_sys_reg_128` for `par_el1`, `rcwmask_el1`, TTBRs, and `vttbr_el2`. It validates `mrrs/msrr` register-pair syntax and D128 feature gating.
