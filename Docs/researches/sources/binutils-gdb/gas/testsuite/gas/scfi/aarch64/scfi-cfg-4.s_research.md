# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-cfg-4.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/aarch64/scfi-cfg-4.s`
Purpose: forward-flow SCFI testcase where one path saves/restores `x19` and another does not before merging at exit. Symbols/config: `foo`; explicit CFI reset at `.L3` before branch to shared epilogue. Dependencies/integration: state merging and path-sensitive callee-save tracking. Risks/study: good example of manual CFI repair around asymmetric control flow.
