# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_3.s

Source group: `group-000217-8cd7fba14661`
Grouped report: `Docs/researches/groups/group-000217-8cd7fba14661_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-movprfx_3.s`
Purpose: invalid case where the prefixed register is consumed as an input in the next valid SVE instruction. `neg z1.s, p0/m, z1.s` is exactly the hazard later files distinguish from legal destructive forms. Integration role: helps ensure operand-role analysis is correct, not just register-name matching.
