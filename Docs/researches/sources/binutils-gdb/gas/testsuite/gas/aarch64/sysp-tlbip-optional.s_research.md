# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sysp-tlbip-optional.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysp-tlbip-optional.s`
Tests `tlbip` operand optionality versus raw `sysp` permissiveness under `.arch armv9.4-a+d128`; comments note that F_HASXT-marked `tlbip` forms require at least one GPR while direct `sysp` does not. This is a good study file for alias-level operand policy differing from raw instruction syntax.
