# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/deposit.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/deposit.s`
Older deposit/extract-style coverage for `dep/zdep`, variable-width forms `vdep/zvdep`, and immediate-source variants `depi/zdepi/vdepi/zvdepi`. The important configuration is field-position/width syntax (`5,10`, `4,10`) and signed immediates like `-1`; integration role is parser/encoder coverage of bitfield insertion forms, with limited checking of boundary widths.
