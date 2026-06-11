# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-sub-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-sub-1.s`
Purpose: positive SCFI testcase for large immediate stack allocation via `subq`. Symbols/config: `foo`; `subq $120008,%rsp`, `.cfi_def_cfa_offset 120016`. Dependencies/integration: large CFA offset tracking. Risks/study: boundary-ish stack-size test.
