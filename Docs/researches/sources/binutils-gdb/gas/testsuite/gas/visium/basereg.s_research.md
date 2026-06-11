# Research: sources/binutils-gdb/gas/testsuite/gas/visium/basereg.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/visium/basereg.s`
Purpose: negative test for “base register not ready” hazards. Important symbols/configuration: DejaGnu directives `{ dg-do assemble }`, `{ dg-options "-mtune=mcm" }`; each marked instruction expects a `dg-error`. Dependencies/integration: validates assembler scheduling/operand-readiness diagnostics under MCM tuning. Risks/study: comments encode the expected failure contract; important for hazard-check logic, not encoding.
