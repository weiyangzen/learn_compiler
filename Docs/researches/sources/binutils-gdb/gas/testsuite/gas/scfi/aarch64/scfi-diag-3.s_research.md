# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-diag-3.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-diag-3.s`
Purpose: diagnostic testcase for branch-to-symbol-plus-addend making CFG construction ineligible. Symbols/config: `foo`; `b symbol+1`. Dependencies/integration: SCFI should bail out when target analysis is ambiguous. Risks/study: intentionally tiny unsupported-pattern file.
