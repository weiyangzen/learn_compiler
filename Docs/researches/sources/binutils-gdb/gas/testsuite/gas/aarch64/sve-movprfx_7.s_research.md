# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_7.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_7.s`
Purpose: invalid section transition while a MOVPRFX sequence is open. Starting `.section foo` before the consumer should force a diagnostic. Integration role: checks that prefix state is scoped across section switches and must be closed before control leaves the current sequence context.
