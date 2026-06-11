# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-cfg-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-cfg-2.s`
Purpose: unsupported CFG testcase for direct branch to symbol-plus-addend. Symbols/config: `foo`; `jmp RangeLimit+1`. Dependencies/integration: nonzero addend complicates target analysis, so SCFI should skip the function. Risks/study: minimal unsupported-pattern marker.
