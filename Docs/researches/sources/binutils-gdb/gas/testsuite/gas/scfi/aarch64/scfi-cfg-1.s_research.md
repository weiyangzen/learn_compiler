# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-cfg-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-cfg-1.s`
Purpose: positive SCFI CFG and forward-state propagation testcase with loop and multiple internal branches. Symbols/config: `foo`; standard frame setup, loop over GOT-like structure, call to `strcmp`, shared epilogue with CFI restore directives. Dependencies/integration: CFG builder plus forward SCFI state merging. Risks/study: good realistic function-shape example.
