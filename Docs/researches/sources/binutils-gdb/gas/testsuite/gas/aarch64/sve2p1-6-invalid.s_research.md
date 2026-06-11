# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-6-invalid.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2p1-6-invalid.s`
Negative tests for `tblq`, `tbxq`, `uzpq1/2`, and `zipq1/2`, exercising wrong brace usage, wrong types, malformed tuple syntax, and bad operand classes. The parser risk is distinguishing single-register operands from brace-wrapped tables only where required.
