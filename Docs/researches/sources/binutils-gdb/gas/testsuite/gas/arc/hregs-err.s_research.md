# Research: sources/binutils-gdb/gas/testsuite/gas/arc/hregs-err.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/hregs-err.s`
Purpose: negative test for high-register restrictions in short forms. Important symbols/config: `.cpu HS`, `ld_s`, `add_s`, `mov_s.ne` with expected errors around `r32`, `pcl`, and range checks. Dependencies: HS register aliases and compact-encoding operand validator. Integration role: ensures assembler enforces special short-form register subsets. Risks/study: precise diagnostics matter; inline `dg-error` strings are part of contract.
