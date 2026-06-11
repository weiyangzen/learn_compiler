# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-fp-diag-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-fp-diag-2.s`
Purpose: warning testcase for a likely false positive asymmetrical restore around `%rbx` used as scratch while FP-based CFA is active. Symbols/config: `foo`; realistic compiled-code shape, comment explains the warning is noisy rather than truly wrong. Dependencies/integration: SCFI heuristic warning behavior. Risks/study: useful to judge warning precision.
