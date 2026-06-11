# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-diag-2.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-diag-2.s`
Purpose: diagnostic testcase for unreachable code and CFG exclusion after an unconditional branch. Symbols/config: `foo`; code at `.L2` should be unreachable, while `.L1` contains the real epilogue and CFI restores. Dependencies/integration: CFG builder and warning emission. Risks/study: comments clarify the expected unreachable-block warning.
