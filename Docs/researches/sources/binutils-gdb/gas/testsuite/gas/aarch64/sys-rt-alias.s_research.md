# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sys-rt-alias.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sys-rt-alias.s`
Tests system-instruction aliases where `Rt!=31` is architecturally undefined or changes validity, using raw `sys` forms for TLBI/PLBI/MLBI/IC cases. Integration role: confirm GAS accepts the syntax while preserving explicit `Rt` encoding choices and alias mapping.
