# Research: sources/binutils-gdb/gas/testsuite/gas/mips/r5900-no-fix.s

Source group: `group-000261-ba8496208b12`
Grouped report: `Docs/researches/groups/group-000261-ba8496208b12_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/r5900-no-fix.s`
Counterpart to the short-loop workaround test: `test_no_mfix_r5900` proves `-mno-fix-r5900` suppresses delay-slot NOP insertion; it validates option gating rather than instruction semantics, and the single loop is the only meaningful symbol.
