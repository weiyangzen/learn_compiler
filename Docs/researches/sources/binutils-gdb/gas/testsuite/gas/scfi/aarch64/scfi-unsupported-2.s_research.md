# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-unsupported-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-unsupported-2.s`
Purpose: unsupported-pattern testcase for SVE callee-saved Z-register stack ops. Symbols/config: `foo`; `st1d z8.d,p2,[sp,#1,mul vl]`. Dependencies/integration: SCFI currently does not model SVE vector saves. Risks/study: exact unsupported feature marker.
