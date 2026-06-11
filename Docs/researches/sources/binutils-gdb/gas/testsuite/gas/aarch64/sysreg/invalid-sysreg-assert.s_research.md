# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/invalid-sysreg-assert.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sysreg/invalid-sysreg-assert.s`
Regression test for a past parser assertion failure: malformed `msr 000000...` should diagnose cleanly instead of crashing. Its value is robustness, not architecture semantics.
