# Research: sources/binutils-gdb/gas/testsuite/gas/arm/vldmw-bad.s

Source group: `group-000222-0d4e57bd08f1`
Grouped report: `Docs/researches/groups/group-000222-0d4e57bd08f1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/vldmw-bad.s`
Negative companion to `vldm.s`: it uses `pc!` writeback with `vldmia`/`vstmia`, which should be rejected. Study note: this is specifically about operand legality, not instruction encoding variety.
