# Research: sources/binutils-gdb/gas/testsuite/gas/arm/bl-local-v4t.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/bl-local-v4t.s`
Purpose: ARMv4T local branch/call relocation coverage. Important symbols/config: Thumb code calling local Thumb/ARM and undefined symbols with `bl/beq/b`, then ARM `foo2`. Dependencies: old interworking relocation rules and local/nonlocal branch handling. Integration role: regression for v4T mixed-state control flow. Risks/study: `fooundefarm/fooundefthumb` ensure undefined-symbol relocation paths.
