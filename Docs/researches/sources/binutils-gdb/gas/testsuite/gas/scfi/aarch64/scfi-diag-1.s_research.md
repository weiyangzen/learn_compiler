# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-diag-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-diag-1.s`
Purpose: diagnostic testcase for unsupported/invalid stack save form. Symbols/config: `foo`; `str x19,[sp,x1]` only. Dependencies/integration: SCFI should reject non-constant stack offset usage. Risks/study: tiny but precise failure case.
